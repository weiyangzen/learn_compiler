# Research: sources/binutils-gdb/ld/ldctor.h

Source group: `group-000495-acfe2d456b92`
Grouped report: `Docs/researches/groups/group-000495-acfe2d456b92_research.md`

## `sources/binutils-gdb/ld/ldctor.h`
- Purpose: public interface and data model for constructor/set support.
- Important symbols: `constructor_list`, `constructors_sorted`, `sets`; `struct set_info` describes one synthesized set keyed by linker hash entry plus reloc kind; `struct set_element` stores optional symbol name plus `(section, value)` payload.
- Dependencies: depends on linker AST/list types (`lang_statement_list_type`) and BFD types (`bfd_link_hash_entry`, `bfd_reloc_code_real_type`, `asection`, `bfd_vma`).
- Integration role: lets parsing/symbol-collection code enqueue set members and later invoke `ldctor_build_sets` to inject the synthetic output statements.
- Risks: list nodes are mutable in two modes (`u.next` during accumulation, `u.idx` during sort), so callers must respect the build phase split.
- Study notes: header makes clear the design assumption that constructor sorting is link-global, not per-script-region.
