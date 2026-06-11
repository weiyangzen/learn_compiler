# Research: sources/binutils-gdb/ld/ldexp.c

Source group: `group-000495-acfe2d456b92`
Grouped report: `Docs/researches/groups/group-000495-acfe2d456b92_research.md`

## `sources/binutils-gdb/ld/ldexp.c`
- Purpose: expression-tree construction, folding, symbol assignment, and linker-script expression semantics.
- Important symbols/configuration: global `expld` (`struct ldexp_control`) carries phase, current dot/section, assignment state, and DATA_SEGMENT state; AST constructors `exp_intop`, `exp_relop`, `exp_binop`, `exp_assign`, `exp_provide`, etc.; evaluator core `exp_fold_tree_1`; definedness tracking via `definedness_table` and `struct definedness_hash_entry`.
- Dependencies: deeply coupled to linker-script parsing (`ldlex_filename`, `lineno`, token codes from `ldgram.h`), linker hash/BFD symbol state (`bfd_wrapped_link_hash_lookup`, `bfd_link_hash_lookup`), output-section/memory-region lookups, and diagnostics via `fatal`/`einfo`.
- Integration role: this is the semantic engine for linker scripts and `--defsym`. It resolves constants vs section-relative values, updates linker-defined symbols across multiple link phases, preserves information for `DEFINED()`, and finalizes some absolute script symbols into section-relative ones.
- Risks: semantics are intentionally phase-dependent and sometimes nonintuitive (`lang_first_phase_enum`, `lang_mark_phase_enum`, `lang_final_phase_enum`, etc.); assignment to `.` has many special cases and can keep sections alive; arithmetic on section-relative values degrades to absolute/plain-number behavior in ways that are easy to misuse; invalid expressions may be temporarily tolerated before final phases.
- Study notes: visible special operators include `SIZEOF_HEADERS`, `SEGMENT_START`, `DATA_SEGMENT_ALIGN`, `DATA_SEGMENT_RELRO_END`, `NEXT`, `ALIGN`, `DEFINED`, `ORIGIN`, `LENGTH`; constant folding is opportunistic but explicitly excludes operators whose meaning depends on layout phase.
