# Research: sources/bpf-next/arch/powerpc/perf/8xx-pmu.c

Source group: `group-000838-a729f764ad4e`
Grouped report: `Docs/researches/groups/group-000838-a729f764ad4e_research.md`

## `sources/bpf-next/arch/powerpc/perf/8xx-pmu.c`
Purpose: minimal PMU driver for PPC 8xx, exposing cycles, instructions, and ITLB/DTLB miss counters to perf.

Important symbols/configuration: `event_type()` maps perf generic/cache types to four local IDs; `get_insn_ctr()` composes an instruction count from `instruction_counter` and `SPRN_COUNTA`; `mpc8xx_pmu_add()/read()/del()` manage reference-counted enablement and snapshot/delta accounting; `init_mpc8xx_pmu()` initializes SPRs and registers the PMU early.

Dependencies/integration: uses global counters supplied elsewhere (`itlb_miss_counter`, `dtlb_miss_counter`, `instruction_counter`), SPR accessors, and text patching hooks (`patch__itlbmiss_*`, `patch__dtlbmiss_*`) to divert miss handlers into perf-aware counting paths. Registered as `"cpu"` raw PMU via `early_initcall`.

Risks: instruction counting is stitched together from split state and depends on retrying for consistency; ITLB/DTLB counting mutates live code through patch sites, so correctness depends on patch targets and refcount transitions; unsupported raw events return `-EOPNOTSUPP`, so interface surface is intentionally narrow.

Study notes: this file is self-contained and much simpler than Book3S/FSL PMUs. The interesting bit is that TLB miss “counters” are really software counters enabled by branch patching, not native PMCs.
