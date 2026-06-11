# Research: sources/binutils-gdb/gprofng/src/symtab.h

Source group: `group-000476-b85bd1f9610c`
Grouped report: `Docs/researches/groups/group-000476-b85bd1f9610c_research.md`

## `sources/binutils-gdb/gprofng/src/symtab.h`
- Purpose: symbol-table data model for mapping addresses to human-readable profiling information.
- Important symbols/config: `Sym` struct with address bounds, function/source identity, basic-block arrays (`NBBS` fixed at 10), histogram stats, call-graph stats, and caller/callee arc links; `Sym_Table`; APIs `get_symtab`, `sym_lookup`, `symtab_finalize`.
- Dependencies: `source.h` and external `bfd_vma`/`arc` definitions.
- Integration role: this is the canonical per-symbol representation used by classic gprof-style reporting, call graph propagation, and address lookup.
- Risks: `NBBS` is fixed-size and may truncate detailed BB metadata; heavy struct packing with many responsibilities increases mutation complexity; external ownership of `name`/`file` is implicit.
- Study notes: comments clarify the core contract: `addr` and `name` are always valid, while file/line may be absent.
