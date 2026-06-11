# Research: sources/bpf-next/drivers/clk/microchip/Makefile

Source group: `group-001115-dcd74d1b5cb5`
Grouped report: `Docs/researches/groups/group-001115-dcd74d1b5cb5_research.md`

## `sources/bpf-next/drivers/clk/microchip/Makefile`
- Purpose/integration: Build wiring for Microchip clock objects: PIC32 common core (`clk-core.o`), PIC32MZDA driver, and MPFS drivers (`clk-mpfs.o`, `clk-mpfs-ccc.o`).
- Important details/risks: `CONFIG_MCHP_CLK_MPFS` builds two distinct drivers, so the MPFS clock stack is intentionally split across the MSS clock controller and CCC block. Any Kconfig or object-name drift here would silently drop probe support despite correct source code.
