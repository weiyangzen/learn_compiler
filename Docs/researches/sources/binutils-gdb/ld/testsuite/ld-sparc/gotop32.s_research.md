# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/gotop32.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/gotop32.s`
32-bit SPARC GOT-data-operation test using `%gdop_*` relocations. It defines visible `sym` and local `local_sym`, then function `foo` computes GOT base and performs `ld [%l7 + %l1], %i0, %gdop(sym/local_sym)` after synthesizing hi/lo pieces. Integration role is validating special GOT data-op relocation forms for visible and local symbols. Risk/study: the extra relocation annotation on the load is the central feature, not the surrounding control flow.
