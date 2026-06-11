# Research: sources/binutils-gdb/gdb/features/or1k.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/or1k.c`
Generated generic OR1K target description without OS ABI tagging. It mirrors the Linux builder except for the missing `set_tdesc_osabi` call. Study note: because the feature set is identical to Linux, frontends relying solely on register descriptions cannot distinguish bare-metal and Linux OR1K targets.
