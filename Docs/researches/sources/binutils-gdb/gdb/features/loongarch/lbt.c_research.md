# Research: sources/binutils-gdb/gdb/features/loongarch/lbt.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/loongarch/lbt.c`
Generated builder for LoongArch binary-translation-related state under feature `org.gnu.gdb.loongarch.lbt`. It registers four 64-bit scratch registers plus 32-bit `eflags` and `ftop`, suggesting emulation/compatibility bookkeeping rather than native core state. Integration depends on `gdbsupport/tdesc.h`; risk is semantic opacity because the file gives names and widths but not architectural behavior, so consumers must already understand the LBT extension.
