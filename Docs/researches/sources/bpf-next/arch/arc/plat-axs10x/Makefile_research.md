# Research: sources/bpf-next/arch/arc/plat-axs10x/Makefile

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/plat-axs10x/Makefile`
Purpose: build rule for AXS10x platform support. It compiles `axs10x.o` when `CONFIG_ARC_PLAT_AXS10X` is enabled. Integration role is straightforward platform object selection. Study note: all platform specialization lives in one source file behind Kconfig guards.
