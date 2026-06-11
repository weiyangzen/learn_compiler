# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-unaligned.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-unaligned.c`
Comprehensive unaligned-access fixture with a packed-ish `data` aggregate, runtime `size`/`offset` selectors, and helper routines for 16-byte-ish paired accesses (`write_size8twice`, `read_size8twice`), including AArch64 `stp`/`ldp` inline asm. It tests watchpoints across different widths and alignments, plus architecture-specific multiword instructions; the dummy `volatile_dummy` store resolves breakpoint/watchpoint ambiguity. Risks are substantial: target-specific inline asm, endianness/layout assumptions, and harness control of `size`/`offset`.
