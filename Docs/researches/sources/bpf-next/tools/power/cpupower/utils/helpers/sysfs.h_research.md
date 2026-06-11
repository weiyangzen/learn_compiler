# Research: sources/bpf-next/tools/power/cpupower/utils/helpers/sysfs.h

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/helpers/sysfs.h`
Header for sysfs helper constants and APIs. It centralizes `PATH_TO_CPU`, line/path buffer sizes, CPU online queries, cpuidle state accessors, and generic sched hooks. Integration role is to keep sysfs ABI path conventions consistent across helpers and command code. Study note: `MAX_LINE_LEN`/`SYSFS_PATH_MAX` here differ from similarly named values in `powercap.h`, so callers must watch which header they are using.
