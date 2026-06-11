# Research: sources/bpf-next/include/linux/mtd/spi-nor.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/spi-nor.h`
- Purpose: central SPI NOR protocol, capability, and controller abstraction.
- Key symbols: extensive opcode/status/register definitions, SPI protocol encoding macros and `enum spi_nor_protocol`, hardware capability masks, `struct spi_nor_controller_ops`, `enum spi_nor_cmd_ext`, and `struct spi_nor`.
- Dependencies/integration: SPI NOR core uses this to negotiate read/program protocols with controllers and expose the device as `mtd_info`. Risk/study notes: protocol/capability masks are priority-ordered, so controller capability bits directly influence chosen fast-paths; DTR opcode-extension semantics are explicit and vendor-sensitive.
