# Research: sources/bpf-next/tools/testing/selftests/proc/proc-uptime-001.c

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/proc-uptime-001.c`
- Purpose: checks monotonicity of `/proc/uptime` boot time and `CLOCK_BOOTTIME` in a single-threaded loop.
- Important symbols: `proc_uptime(fd)` and `clock_boottime()` come from `proc-uptime.h`; loop runs until uptime advances by 100 centiseconds.
- Dependencies/integration: depends on helper parsing in `proc-uptime.h` and the kernel’s boottime clock.
- Risks/study notes: intentionally ignores idle-time monotonicity; comparison is centisecond-granularity.
