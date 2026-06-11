# Research: sources/binutils-gdb/gdb/objfiles.h

Source group: `group-000335-00fc19d11f52`
Grouped report: `Docs/researches/groups/group-000335-00fc19d11f52_research.md`

## `sources/binutils-gdb/gdb/objfiles.h`
Purpose: defines `objfile`, `obj_section`, per-BFD storage, iterators, and the public API for symbol-file/object-file management. Important symbols/configuration: `objfile_per_bfd_storage`, `obj_section`, `objfile`, section-index macros (`SECT_OFF_*`), minimal-symbol iteration, separate-debug iteration, relocation-offset APIs, and JIT/static-link related members. Dependencies/integration: foundational header used across symbol lookup, relocations, quick symbols, JIT support, program-space bookkeeping, and BFD-backed section handling. Risks/study notes: many invariants are implicit in comments, especially around section offsets, separate-debug backlinks, and obstack lifetimes; `objfile` mixes ownership, caches, registry hooks, and symbol-reader interfaces, so it is a high-coupling structure.
