# Research: sources/bpf-next/arch/mips/bcm63xx/Kconfig

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm63xx/Kconfig`
Purpose: CPU-family selection for BCM63xx with per-SoC ISA/PCI feature wiring. Important config: `BCM63XX_CPU_*` options select BMIPS variants and `HAVE_PCI`; board submenu is sourced afterwards. Integration: build-time gate for most SoC-specific code in this subtree. Study note: board support is layered on top of CPU support, not independent of it.
