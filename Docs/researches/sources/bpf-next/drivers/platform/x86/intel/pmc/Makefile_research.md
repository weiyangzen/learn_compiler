# Research: sources/bpf-next/drivers/platform/x86/intel/pmc/Makefile

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmc/Makefile`
- Purpose: build rules for PMC core/platform-driver pair and SSRAM telemetry module.
- Important symbols: `intel_pmc_core-y` aggregates per-platform files like `adl.o`, `mtl.o`, `ptl.o`; separate `intel_pmc_core_pltdrv.o`.
- Integration role: platform-specific register maps compile into the common PMC core module.
- Risks/study notes: split between core and platform-driver objects matters when tracing entrypoints.
