# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/floating-point.json

Source group: `group-004523-5e433b72b87d`
Grouped report: `Docs/researches/groups/group-004523-5e433b72b87d_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/silvermont/floating-point.json`
- Purpose: Silvermont floating-point-specific event subset.
- Important symbols/configuration: only `MACHINE_CLEARS.FP_ASSIST` is defined, using `EventCode 0xC3` and `UMask 0x4`.
- Dependencies: shares the broader `MACHINE_CLEARS` event family with other Silvermont files; relies on standard core PMU parsing.
- Integration role: isolates FP-assist-induced pipeline clears into the floating-point category while the umbrella `MACHINE_CLEARS.ALL` lives elsewhere.
- Risks: category split across files means consumers or maintainers must remember that related `MACHINE_CLEARS` variants are distributed, not centralized.
- Study notes: this is a specialization alias rather than a separate hardware mechanism; compare with `memory.json` and `pipeline.json` machine-clear variants for the full picture.
