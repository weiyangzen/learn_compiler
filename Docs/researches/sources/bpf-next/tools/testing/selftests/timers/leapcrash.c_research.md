# Research: sources/bpf-next/tools/testing/selftests/timers/leapcrash.c

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/timers/leapcrash.c`
Purpose: reproducer for an old leap-second deadlock/hang scenario by repeatedly setting time just before a leap second and hammering `STA_INS`. Important symbols are `clear_time_state()`, `handler()`, and the tight adjtimex loop while time is near `next_leap`. Integration role: historical regression test/demo for kernels vulnerable to a severe bug. Risks/study notes: explicit warning says it may hard hang systems and lose data; this is not a normal CI-safe test.
