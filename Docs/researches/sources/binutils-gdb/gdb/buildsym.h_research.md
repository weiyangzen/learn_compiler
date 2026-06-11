# Research: sources/binutils-gdb/gdb/buildsym.h

Source group: `group-000287-dd15df941983`
Grouped report: `Docs/researches/groups/group-000287-dd15df941983_research.md`

## `sources/binutils-gdb/gdb/buildsym.h`
- Purpose: declares the symbol-table builder API used by symbol readers.
- Important symbols/configuration:
  - `subfile`: per-source-file accumulator with `name`, stable `name_for_id`, pending `line_vector_entries`, deduced `language`, and eventual `symtab`.
  - `linetable_entry_flag` / `linetable_entry_flags`: bitflags for statement/prologue/epilogue markers.
  - `buildsym_compunit`: stateful builder owning pending symbols, subfiles, lexical contexts, macros, and block assembly state.
  - `lexical_context`: snapshot of locals/using-directives/pending-block head when entering a scope; restored by `pop_context`.
  - public accessors expose the mutable symbol vectors and using-directive lists so readers can append directly.
- Dependencies: pulls in `block.h`, `symtab.h`, `addrmap.h`, obstack support, and forward declarations for `objfile`, `symbol`, `compunit_symtab`, `dynamic_prop`.
- Integration role: this header defines the contract between format-specific readers and generic symbol construction; it also documents the expandable/reopenable symtab model.
- Risks:
  - Callers mutate internal vectors directly via accessors, so ordering and ownership rules are external discipline rather than enforced invariants.
  - Reopened compunits use `m_compunit_symtab` without `m_owned_compunit_symtab`; misuse would blur ownership/lifetime expectations.
- Study notes: the header explains the intended granularity well: subfiles share one CU/blockvector, while symbols are staged in `m_local_symbols`, `m_file_symbols`, and `m_global_symbols`.
