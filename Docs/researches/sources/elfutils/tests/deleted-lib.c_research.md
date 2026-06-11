# Research: sources/elfutils/tests/deleted-lib.c

Source group: `group-004722-96bb4756f4de`
Grouped report: `Docs/researches/groups/group-004722-96bb4756f4de_research.md`

## `sources/elfutils/tests/deleted-lib.c`
Purpose: helper library for deleted-binary/process tests; keeps a process alive inside library code. Important symbol: `libfunc`, which sleeps and then executes empty inline asm to prevent tail-call optimization. Dependencies/integration: called from `deleted.c`. Study note: the asm barrier is the key detail because stack/proc inspection needs the frame to remain attributable to this function.
