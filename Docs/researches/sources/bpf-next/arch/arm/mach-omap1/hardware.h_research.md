# Research: sources/bpf-next/arch/arm/mach-omap1/hardware.h

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/hardware.h`
Purpose: central OMAP1 hardware memory-map and register macro header. Important symbols: `OMAP1_IO_ADDRESS()`, helpers `omap_cs0m_phys()` / `omap_cs3_phys()`, interrupt controller base/offset macros, timer/watchdog/TIPB/MPUI/LPG/DSP regions, and many board-agnostic MMIO constants. Integration role: foundational include used across board files, clock code, FIQ code, and common subsystems. Risks/study notes: blends abstract helpers with many raw addresses; comments reflect board-era boot-mode assumptions such as CS0/CS3 swapping via `BM`.
