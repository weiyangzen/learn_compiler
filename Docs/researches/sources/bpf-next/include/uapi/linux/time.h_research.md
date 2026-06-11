# Research: sources/bpf-next/include/uapi/linux/time.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/time.h`
Purpose: legacy/public time-related type and clock-id definitions. Important symbols: userspace `timespec`/`timeval`/`itimerspec`/`itimerval`, `struct timezone`, `ITIMER_*`, `CLOCK_*` ids including `CLOCK_AUX` range, and `TIMER_ABSTIME`; depends on `<linux/types.h>` and `<linux/time_types.h>`. Integration role: classic userspace time ABI and identifiers shared across syscalls and other headers. Risks/study: this header mixes old time32-facing structs with newer ids, so y2038-safe code often needs the `time_types.h` alternatives.
