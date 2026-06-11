# Research: sources/bpf-next/drivers/spi/spi-sg2044-nor.c

Source group: `group-003309-ca3047f89a7a`
Grouped report: `Docs/researches/groups/group-003309-ca3047f89a7a_research.md`

## `sources/bpf-next/drivers/spi/spi-sg2044-nor.c`

- Purpose: SPI-mem NOR controller driver for Sophgo SG2044/SG2042 SPIFMC hardware.
- Important symbols/configuration: controller register block around `SPIFMC_CTRL`, `SPIFMC_TRAN_CSR`, FIFO port/level registers, chip-specific `struct sg204x_spifmc_chip_info` controlling optional `SPIFMC_OPT` usage and RX FIFO interrupt trigger level.
- Core flow: `sg2044_spifmc_exec_op()` locks the controller and routes addressless ops to `sg2044_spifmc_trans_reg()` or addressed ops to read/write/command helpers; reads are chunked into `SPIFMC_MAX_READ_SIZE` pieces and then FIFO-drained.
- Dependencies/integration: SPI memory framework only (`mem_ops.exec_op`), common clock, platform MMIO, simple mutex serialization.
- Integration role: specialized NOR-facing controller, not a generic SPI engine; supports dual/quad mode flags at controller registration level, though op validation is minimal in this file.
- Risks: `sg2044_spifmc_trans()` return value is ignored and `sg2044_spifmc_exec_op()` always returns 0, masking transfer failures; no `supports_op` callback, so unsupported op shapes are not screened here; bus-width bits are mostly initialized/cleared but not derived from `spi_mem_op`.
- Study notes: addressed reads/writes are FIFO-scripted transactions where command/address/dummy bytes are pushed into the FIFO before kicking `GO_BUSY`; register ops use a different path with optional FIFO flush suppression.
