# Research: sources/binutils-gdb/gas/testsuite/gas/bfin/loop_temps.s

Source group: `group-000222-0d4e57bd08f1`
Grouped report: `Docs/researches/groups/group-000222-0d4e57bd08f1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/bfin/loop_temps.s`
Large compiler-emitted Blackfin function `_filter_mem16` with nested hardware loops, many temporaries, stack slots, and MAC operations. It is valuable as realistic integration coverage for loop directives, DAG registers, and mixed parallel/MAC syntax under heavy codegen.
