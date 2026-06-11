# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-10b.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-10b.c`
TLS definition side for `size-10a.c`. It defines `__thread char bar[10]`, binds `size_of_bar` to assembler name `bar@SIZE`, and exposes `bar_size = &size_of_bar`; `get_bar` mutates the TLS array. Integration role is verifying that `bar@SIZE` is legal for TLS objects and that the produced value survives through a C pointer variable. Study note: `bar_size` is a pointer-sized value carrying the numeric size.
