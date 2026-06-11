# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/perf_event.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/perf_event.c`
Implements SH-4A PMU support for Linux perf with two hardware counters. Important pieces are the raw/general event maps (`sh4a_general_events`, `sh4a_cache_events`), counter control helpers (`sh4a_pmu_read/enable/disable`), SH-X3-specific `PPC_PMCAT` relocation, and the `sh_pmu` descriptor registered in `early_initcall`. Dependencies are the arch perf infrastructure (`register_sh_pmu`, `struct sh_pmu`), boot CPU feature flags, and direct MMIO into undocumented counter blocks. Biggest risk is hardware ambiguity: comments explicitly note undocumented SH-X3 behavior, only two counters are exposed, raw event masks are narrow, and PMCAT clear bits must preserve emulator-reserved bits.
