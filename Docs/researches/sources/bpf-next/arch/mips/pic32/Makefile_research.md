# Research: sources/bpf-next/arch/mips/pic32/Makefile

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pic32/Makefile`
Purpose: top-level build wiring for PIC32 arch code. Key configuration: always builds `common/` under `CONFIG_MACH_PIC32` and `pic32mzda/` under `CONFIG_PIC32MZDA`. Integration role: reflects the Kconfig split between shared PIC32 code and SoC-specific code.
