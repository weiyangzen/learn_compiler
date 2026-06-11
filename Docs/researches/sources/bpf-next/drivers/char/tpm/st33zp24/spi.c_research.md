# Research: sources/bpf-next/drivers/char/tpm/st33zp24/spi.c

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/st33zp24/spi.c`
- Provides the ST33ZP24 SPI transport, including protocol framing, device-specific status codes, and latency probing.
- Key symbols: `st33zp24_status_to_errno()`, `st33zp24_spi_send()`, `st33zp24_spi_read8_reg()`, `st33zp24_spi_evaluate_latency()`, and `spi_phy_ops`.
- Dependencies: SPI sync transfer API, shared ST33 core probe/remove/PM routines, and ST33 register/protocol constants local to this file.
- Integration role: SPI frontend for the shared ST33 core; probe first learns chip latency by reading `TPM_INTF_CAPABILITY`.
- Risks/study notes: send and recv return conventions differ subtly; `st33zp24_spi_read8_reg()` returns raw status, while `st33zp24_spi_recv()` converts to byte count only on success.
