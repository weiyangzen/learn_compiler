# Research: sources/bpf-next/arch/powerpc/platforms/52xx/lite5200_pm.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/52xx/lite5200_pm.c`
Purpose: Lite5200-specific suspend implementation, especially deep sleep (`PM_SUSPEND_MEM`) that saves broad MMIO state and executes SRAM-resident low-level code. Important symbols: mapped block pointers (`cdm`, `pic`, `bes`, `xlb`, `gps`, `gpw`, `pci`, `sram`, `mbar`), lifecycle hooks `lite5200_pm_prepare/enter/finish/end`, register save/restore helpers, and exported `lite5200_pm_init()`. Dependencies are OF resource lookup, assembly helper `lite5200_low_power`, shared `saved_sram`, and generic suspend framework. Integration role: installs a `platform_suspend_ops` distinct from generic MPC52xx standby suspend. Risks/study notes: large manual save/restore coverage is brittle and hardware-specific; if register layouts or hidden state differ, resume correctness is hard to reason about.
