# Research: sources/binutils-gdb/gdb/addrmap.h

Source group: `group-000276-6db9cd109c61`
Grouped report: `Docs/researches/groups/group-000276-6db9cd109c61_research.md`

## `sources/binutils-gdb/gdb/addrmap.h`
Purpose: public interface for the fixed and mutable address-map abstractions.

Important symbols/configuration:
- `addrmap` base class exposes `find` and `foreach`.
- `addrmap_fixed` stores a sorted array of `addrmap_transition`.
- `addrmap_mutable` exposes `set_empty` and `clear`; move-only, non-copyable.
- `addrmap_dump` is the shared debugging/inspection utility.

Dependencies/integration:
- Depends on `function-view.h`, `gdb_obstack.h`, and `splay-tree.h`.
- Designed for mapping code addresses to internal objects like blocks, symtabs, or psymtabs.

Risks:
- The API intentionally exposes only one mutation primitive (`set_empty`), so callers must fit its “fill unassigned holes” semantics.
- Inclusive-end semantics differ from many interval APIs and are easy to misuse.
- `addrmap_fixed` ownership is obstack-based; lifetime assumptions matter.

Study notes:
- Read the long `set_empty` comment; it explains the intended lexical-block use case and why overwrite-free semantics are the core operation.
- The base class uses virtual private workers, so both const and mutable callers share one abstraction.
