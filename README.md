# Lavinia_Estacionamento_2026

USE estacionamento;

CREATE TABLE locacao_avulsa (
    id INT AUTO_INCREMENT PRIMARY KEY,
    cliente_id INT NOT NULL,
    vaga_numero INT NOT NULL,
    convenio_id INT,
    placa VARCHAR(7) NOT NULL,
    entrada DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    saida DATETIME,
    comprovante_convenio BOOLEAN NOT NULL DEFAULT FALSE,
    valor DECIMAL(10,2),
    CONSTRAINT fk_locacao_cliente FOREIGN KEY (cliente_id) REFERENCES cliente(id),
    CONSTRAINT fk_locacao_vaga FOREIGN KEY (vaga_numero) REFERENCES vaga(numero),
    CONSTRAINT fk_locacao_convenio FOREIGN KEY (convenio_id) REFERENCES convenio(id),
    CONSTRAINT ck_locacao_placa CHECK (placa REGEXP '^[A-Z]{3}[0-9][A-Z0-9][0-9]{2}$'),
    CONSTRAINT ck_locacao_saida CHECK (saida IS NULL OR saida > entrada),
    CONSTRAINT ck_locacao_valor CHECK (valor >= 0),
    CONSTRAINT ck_locacao_comprovante CHECK (convenio_id IS NOT NULL OR comprovante_convenio = FALSE)
);
 
CREATE TABLE historico_precos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    vaga_numero INT NOT NULL,
    periodo VARCHAR(8) NOT NULL,
    data DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    preco_antigo DECIMAL(10,2) NOT NULL,
    preco_novo DECIMAL(10,2) NOT NULL,
    usuario VARCHAR(100) NOT NULL,
    CONSTRAINT fk_historico_vaga FOREIGN KEY (vaga_numero) REFERENCES vaga(numero),
    CONSTRAINT ck_historico_periodo CHECK (periodo IN ('DIURNO', 'PERNOITE'))
);
 
CREATE TABLE contratos_finalizados (
    id INT PRIMARY KEY,
    cliente_id INT NOT NULL,
    tipo VARCHAR(10) NOT NULL,
    qtd_vagas INT NOT NULL,
    data_inicio DATE NOT NULL,
    data_fim DATE NOT NULL,
    forma_pagamento VARCHAR(10) NOT NULL,
    valor_total DECIMAL(12,2) NOT NULL,
    CONSTRAINT fk_finalizado_cliente FOREIGN KEY (cliente_id) REFERENCES cliente(id),
    CONSTRAINT ck_finalizado_tipo CHECK (tipo IN ('MENSAL', 'EVENTO')),
    CONSTRAINT ck_finalizado_qtd_vagas CHECK (qtd_vagas > 0),
    CONSTRAINT ck_finalizado_forma_pagamento CHECK (forma_pagamento IN ('A_VISTA', 'PARCELADO')),
    CONSTRAINT ck_finalizado_valor_total CHECK (valor_total > 0),
    CONSTRAINT ck_finalizado_datas CHECK (data_fim >= data_inicio)
);

DELIMITER $$

CREATE PROCEDURE vagas_disponiveis(IN p_inicio DATE, IN p_fim DATE)
BEGIN
    SELECT v.numero AS vaga, 'DIURNO' AS periodo, v.valor_diurno AS valor
    FROM vaga v
    WHERE NOT EXISTS (
        SELECT 1
        FROM contrato_vaga cv
        JOIN contrato c ON c.id = cv.contrato_id
        WHERE cv.vaga_numero = v.numero
          AND cv.periodo = 'DIURNO'
          AND c.data_inicio <= p_fim
          AND c.data_fim >= p_inicio
    )
    UNION ALL
    SELECT v.numero, 'PERNOITE', v.valor_pernoite
    FROM vaga v
    WHERE NOT EXISTS (
        SELECT 1
        FROM contrato_vaga cv
        JOIN contrato c ON c.id = cv.contrato_id
        WHERE cv.vaga_numero = v.numero
          AND cv.periodo = 'PERNOITE'
          AND c.data_inicio <= p_fim
          AND c.data_fim >= p_inicio
    )
    ORDER BY vaga, periodo;
END$$

DELIMITER ;
