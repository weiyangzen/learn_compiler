# Research: sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1550_spi.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/au1550_spi.h`
Platform-data contract for the Au1550 PSC SPI controller driver. `struct au1550_spi_info` carries the PSC input clock, chipselect count, and board-provided activate/deactivate chipselect hooks with polarity handling. Integration role is narrow but important: board code owns external chipselect wiring policy. Risk/study note: correctness depends on board callbacks matching electrical polarity and timing expectations.
