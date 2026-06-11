# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/other.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/a64fx/other.json`
Defines A64FX miscellaneous raw PMU events outside the pipeline/SVE taxonomies: `UOP_SPLIT`, the `LD_COMP_WAIT*` stall-family (`0x180`-`0x188`), commit-width buckets (`_0INST_COMMIT`..`_4INST_COMMIT`), `UOP_ONLY_COMMIT`, `SINGLE_MOVPRFX_COMMIT`, `EA_CORE`, and L1/L2 hardware-prefetch request counters. It depends only on raw `EventCode` mappings and likely complements sibling files when `perf` builds the vendor event table; risks are mixed units in one file (cycles, events, energy), underscored event names that are awkward as user-facing aliases, and a few descriptions whose “L1 miss” wording still says “waits for L2 cache access.”
