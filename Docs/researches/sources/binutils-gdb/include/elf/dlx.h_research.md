# Research: sources/binutils-gdb/include/elf/dlx.h

Source group: `group-000480-6078ca59446e`
Grouped report: `Docs/researches/groups/group-000480-6078ca59446e_research.md`

## `sources/binutils-gdb/include/elf/dlx.h`
Purpose: DLX relocation enum with preserved dead code showing an older alternative layout. Important symbols are active relocations `R_DLX_RELOC_{8,16,32}`, HI/LO/PCREL forms, and GNU vtable GC relocations; the `#if 0` block records an abandoned scheme with `RELOC_26`. Dependencies/integration: includes `elf/reloc-macros.h` and wraps the enum in `extern "C"` for C++ consumers. Risks/study notes: the disabled block is useful ABI archaeology; changing active numbers would matter because the current enum differs from the commented-out historical plan.
