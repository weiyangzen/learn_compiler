# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/stap-trace.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/stap-trace.c`
Purpose: SystemTap USDT probe test with optional semaphores. Important symbols/config: `USE_PROBES`, `_SDT_HAS_SEMAPHORES`, `TEST`, `TEST2`, `STAP_PROBE1(test, user, x)`, `STAP_PROBE1(test, two, x)`. Dependencies/role: includes `<sys/sdt.h>` and asserts `_SDT_NOTE_TYPE == 3`, so it is tightly coupled to SystemTap v3 note format. Risks/study notes: semaphore-backed and semaphore-less builds are both supported through macros.
