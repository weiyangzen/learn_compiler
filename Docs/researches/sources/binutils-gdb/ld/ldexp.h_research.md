# Research: sources/binutils-gdb/ld/ldexp.h

Source group: `group-000495-acfe2d456b92`
Grouped report: `Docs/researches/groups/group-000495-acfe2d456b92_research.md`

## `sources/binutils-gdb/ld/ldexp.h`
- Purpose: type definitions and public API for linker expression ASTs and evaluation control.
- Important symbols: `etree_type` union and `node_tree_enum`; `etree_value_type`; phase enums `lang_phase_type`, segment-alignment state enums, `seg_align_type`, and global evaluator state `struct ldexp_control`; exported AST builders and evaluators.
- Dependencies: references BFD core types, output-section statements, linker hash entries, and fill data structures.
- Integration role: shared contract between parser, linker-script executor, and consumers that need evaluated VMAs, fills, or absolute ints.
- Risks: many APIs depend on global `expld` state and current phase rather than being pure functions.
- Study notes: the header documents the subtle “symbol assigned from dot/SEGMENT_START/ORIGIN outside output section” tracking used later by `ldexp_finalize_syms`.
