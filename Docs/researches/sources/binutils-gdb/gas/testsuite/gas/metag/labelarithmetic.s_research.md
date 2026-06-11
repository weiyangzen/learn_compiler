# Research: sources/binutils-gdb/gas/testsuite/gas/metag/labelarithmetic.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/metag/labelarithmetic.s`
MetaG label-arithmetic test: it computes immediates from `(loop_start-lbl1)` and `(loop_end-lbl2)` and materializes one via `ADD` directly and one via `MOV`/`ADD` into `A0.0`. This depends on assembler evaluation of same-file label differences in immediate fields. Study note: the paired patterns show both direct and staged consumption of label deltas.
