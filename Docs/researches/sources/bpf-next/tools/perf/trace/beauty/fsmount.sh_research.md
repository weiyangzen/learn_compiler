# Research: sources/bpf-next/tools/perf/trace/beauty/fsmount.sh

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/fsmount.sh`
Purpose: generator for `MOUNT_ATTR_*` flag names. It excludes `MOUNT_ATTR_RELATIME` and allows only names beginning with a capital/number after the prefix so that internal mask macros like `MOUNT_ATTR__ATIME` are handled manually in the C formatter.
