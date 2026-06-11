# Research: sources/bpf-next/tools/perf/util/tsc.h

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/tsc.h`
Declares the conversion structure and API. Important fields are `time_shift`, `time_mult`, `time_zero`, and the “short time” support fields used for wrapped counters. Integration role is shared ABI helper between event readers and report/dump code. Study note: `arch_get_tsc_freq()` is declared here but implemented elsewhere or weakly stubbed.
