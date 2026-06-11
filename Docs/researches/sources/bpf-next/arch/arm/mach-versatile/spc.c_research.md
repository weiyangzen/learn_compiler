# Research: sources/bpf-next/arch/arm/mach-versatile/spc.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-versatile/spc.c`
- Purpose: driver-like support for the Versatile Express Serial Power Controller, covering wake IRQ masks, resume addresses, cluster powerdown, DVFS/OPP discovery, and per-CPU clock registration.
- Important symbols: `struct ve_spc_drvdata`, `ve_spc_*` control helpers, IRQ-completion protocol around `PWC_STATUS`, OPP parsing via `ve_spc_populate_opps()`, and clock ops `spc_recalc_rate`/`spc_determine_rate`/`spc_set_rate`.
- Dependencies/integration: initialized by `tc2_pm.c`; later registers CPU clocks and OPP tables at `device_initcall`, then exposes a `vexpress-spc-cpufreq` platform device.
- Risks/study notes: global singleton `info` means one SPC instance only; timeout-based semaphore/completion protocol is central; cluster numbering depends on runtime `a15_clusid`.
