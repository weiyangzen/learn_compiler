# Research: sources/binutils-gdb/gas/testsuite/gas/mep/relocs-refs.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mep/relocs-refs.s`
Expression-heavy MeP relocation test using globals `foo`, `bar`, `main` and applying them in load offsets, `bsr`, `repeat`, and many `jmp` expressions with arithmetic, shifts, logical ops, `%sizeof(.text/.data)`, and section symbols. It depends on the expression evaluator plus relocation classification rules. Main risk is distinguishing constant-foldable expressions from illegal reloc transforms; study note: this is the visible stress file for reloc-expression algebra.
