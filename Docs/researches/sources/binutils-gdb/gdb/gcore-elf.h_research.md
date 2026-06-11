# Research: sources/binutils-gdb/gdb/gcore-elf.h

Source group: `group-000308-9a83e6627b30`
Grouped report: `Docs/researches/groups/group-000308-9a83e6627b30_research.md`

## `sources/binutils-gdb/gdb/gcore-elf.h`
- Purpose: declarations for generic ELF core-note builders.
- Important symbols/configuration: `gcore_elf_build_thread_register_notes` and `gcore_elf_make_tdesc_note`.
- Dependencies: BFD wrapper types, GDB signal enum, and `gcore.h`.
- Integration role: shared API for corefile-producing code that wants ELF-format notes without embedding the implementation.
- Risks: note-buffer ownership is pointer-based (`unique_xmalloc_ptr<char>` plus `int *note_size`), so callers must follow the mutation protocol correctly.
- Study notes: the interface is intentionally narrow: one function for thread reg notes, one for target-description notes.
