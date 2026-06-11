# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-9b.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-9b.c`
Companion defining `char bar[10]` and exporting `bar@SIZE` via `bar_size`. Purpose is to create a conflicting size producer against `size-9a.c`’s `bar[20]`. Integration is intentionally suspect to test resolution/diagnostics. Risk/study: this file is only meaningful when linked with another conflicting definition.
