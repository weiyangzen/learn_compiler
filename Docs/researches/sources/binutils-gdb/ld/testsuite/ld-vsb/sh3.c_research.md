# Research: sources/binutils-gdb/ld/testsuite/ld-vsb/sh3.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vsb/sh3.c`
Tiny file defining `main_hidden_data` and `main_hidden_func`. Purpose is to provide hidden-ish main-program symbols for weak-hidden tests in another file. Integration is with `test.c`. Study note: definitions are ordinary here; hiding is applied by the consumer declaration side.
