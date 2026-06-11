# Research: sources/bpf-next/include/linux/time32.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/time32.h`
- Purpose: legacy 32-bit time compatibility definitions for pre-time64 interfaces.
- Important symbols: `struct old_itimerspec32`, `old_utimbuf32`, `old_timex32`, converters `get_/put_old_timespec32`, `get_/put_old_itimerspec32`, `get_/put_old_timex32`, `ns_to_kernel_old_timeval()`.
- Dependencies: `time64.h`, `timex.h`, VDSO 32-bit time types.
- Integration role: compatibility syscall paths and old on-disk/wire/kernel ABIs use these types and conversion helpers.
- Risks/study notes: header explicitly marks these interfaces as transitional/2038-problematic; struct layouts are ABI-sensitive and should not be “cleaned up.”
