# Research: sources/binutils-gdb/gdb/features/nds32.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/nds32.c`
Generated full NDS32 target description initializer. It sets architecture with `bfd_scan_arch("n1")`, then emits core, FPU, and system features into `tdesc_nds32` with contiguous numbering. Study note: the architecture string differs from the XML’s `<architecture>nds32</architecture>`, so alias handling in BFD/GDB is an integration point worth remembering.
