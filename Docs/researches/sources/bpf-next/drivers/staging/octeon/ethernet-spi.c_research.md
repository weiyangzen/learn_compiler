# Research: sources/bpf-next/drivers/staging/octeon/ethernet-spi.c

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/octeon/ethernet-spi.c`
- Purpose: SPI4 interface-specific init, error interrupt handling, retrain logic, and slow SPI4000 speed polling.
- Key symbols: `need_retrain[]`, `cvm_oct_spi_spx_int()`, `cvm_oct_spi_rml_interrupt()`, `cvm_oct_spi_enable_error_reporting()`, `cvm_oct_spi_poll()`, `cvm_oct_spi_init()/uninit()`.
- Dependencies/integration: hooked from SPI-mode netdev ops; uses RML shared interrupt plus SPI/STX/SPX CSR blocks and common init/uninit helpers.
- Risks: global `number_spi_ports` and `need_retrain` arrays make interface-wide state shared; polling intentionally serializes SPI4000 checks to avoid TWSI slowness, so status propagation can lag by seconds.
- Study notes: first SPI port on each interface installs the periodic poll hook and error masks.
