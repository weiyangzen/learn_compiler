# Research: sources/bpf-next/tools/power/cpupower/utils/helpers/sysfs.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/helpers/sysfs.c`
Implements raw sysfs access for CPU online state and cpuidle data. Important areas are generic file reads, `sysfs_is_cpu_online`, idlestate existence/read/write helpers, string/numeric accessors (`name`, `desc`, `latency`, `usage`, `time`, `disable`), idlestate counting by directory walk, and cpuidle governor/driver reads. Dependencies are only libc/syscalls plus `sysfs.h`. Integration role is the low-level ABI layer beneath the cpuidle command family and some shared helpers. Risks: write path uses `sizeof(disable)` rather than string length when writing the `disable` file, directory existence assumptions are Linux-specific, and some stubbed sched functions always return `-ENODEV`.
