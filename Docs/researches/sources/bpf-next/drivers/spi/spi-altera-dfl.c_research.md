# Research: sources/bpf-next/drivers/spi/spi-altera-dfl.c

Source group: `group-003299-09f5f6559989`
Grouped report: `Docs/researches/groups/group-003299-09f5f6559989_research.md`

## `sources/bpf-next/drivers/spi/spi-altera-dfl.c`
- Purpose: DFL bus wrapper that instantiates the Altera SPI core behind an indirect register access mechanism on Intel FPGA DFL hardware.
- Important symbols: indirect access helpers `indirect_bus_reg_read/write`, `indirect_regbus_cfg`, `config_spi_host()`, and feature IDs/revisions for MAX10 SPI.
- Dependencies: DFL bus, 64-bit MMIO helpers (`readq/writeq`), regmap custom bus ops, Altera SPI core exports.
- Integration role: translates a DFL feature into a Linux SPI controller, then creates one child SPI device (`m10-n5010` or `m10-d5005`) via `spi_new_device()`.
- Risks: indirect register access busy-waits with a fixed timeout and logs globally via `pr_err`; board info hard-codes `bus_num = 0`, `chip_select = 0`, and `12.5MHz`, which is simple but rigid.
- Study notes: `SPI_CORE_PARAMETER` is the controller capability register; host `mode_bits`, CS count, and BPW mask are derived directly from it.
