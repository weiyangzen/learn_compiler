# Research: sources/bpf-next/arch/sh/boards/mach-r2d/Kconfig

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-r2d/Kconfig`
Purpose: board-revision selection for RTS7751R2D. Important configuration: `RTS7751R2D_PLUS` versus `RTS7751R2D_1`, with help text explaining slot count differences. Integration role: selects which IRQ maps and some device behavior are compiled. Risks/study: `irq.c` has separate controller tables for each revision, and `setup.c` conditionally exposes flash / IRQ use.
