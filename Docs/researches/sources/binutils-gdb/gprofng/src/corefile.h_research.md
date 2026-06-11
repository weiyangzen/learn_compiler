# Research: sources/binutils-gdb/gprofng/src/corefile.h

Source group: `group-000473-dd5cb609e14a`
Grouped report: `Docs/researches/groups/group-000473-dd5cb609e14a_research.md`

## `sources/binutils-gdb/gprofng/src/corefile.h`
This is a small interface for core-file/symbol-table handling in the analyzer side. It exposes global BFD-backed state (`core_bfd`, `core_text_sect`, `core_text_space`, `offset_to_code`), a `function_map` descriptor, and two setup functions: `core_init()` and `symtab_init()`. Dependencies are external BFD types not shown here, so this header’s role is to bridge gprofng code with binutils core/symbol infrastructure. Risks are the global mutable state and implicit initialization order: consumers must know when `core_*` globals are valid.
