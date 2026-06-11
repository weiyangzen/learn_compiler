# Research: sources/bpf-next/tools/power/cpupower/utils/cpupower-set.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/cpupower-set.c`
Implements `cpupower set` for Intel perf-bias, EPP, AMD pstate mode, and turbo/boost toggling. Key parsing targets are `--perf-bias`, `--epp`, `--amd-pstate-mode`, and `--turbo-boost`/`--boost`, with vendor-specific writes delegated to helper functions. Dependencies are the shared CPU capability struct, sysfs online-state checks, and helper setters in `misc.c`. Integration role is the high-level mutating control path for non-frequency-specific power policy knobs. Risks: option validation is strict but thin; some actions apply globally before per-CPU looping (`amd_pstate_mode`, turbo) while others are per-CPU, which matters when reasoning about partial failure semantics.
