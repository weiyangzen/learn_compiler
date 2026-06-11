# Research: sources/bpf-next/tools/perf/trace/beauty/move_mount_flags.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/move_mount_flags.sh`
Extracts `MOVE_MOUNT_*` bit definitions from `mount.h` and builds an `ilog2(bit)+1` indexed array. It assumes all relevant flags are hex power-of-two constants and will miss composite or differently expressed definitions.
