# Research: sources/bpf-next/tools/perf/trace/beauty/mount_flags.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/mount_flags.sh`
Parses `mount.h` and emits `mount_flags[]`, handling both literal numeric `MS_*` values and `(1<<n)` forms. It deliberately excludes masks/composites such as `MSK`, `VERBOSE`, and `MGC_VAL`; risk is that non-power-of-two or reformatted macros need separate treatment or they will be omitted/misindexed.
