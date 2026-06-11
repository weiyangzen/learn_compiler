# Research: sources/binutils-gdb/gdb/features/loongarch/base64.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/loongarch/base64.c`
Generated builder for the 64-bit LoongArch base feature, structurally identical to the 32-bit variant but with 64-bit register widths and `uint64` typing. It depends on `gdbsupport/tdesc.h` and returns the next free register number for chained feature composition. Risk is the same generated-code coupling: consumers depend on exact numbering and widths, so source-of-truth remains `base64.xml`.
