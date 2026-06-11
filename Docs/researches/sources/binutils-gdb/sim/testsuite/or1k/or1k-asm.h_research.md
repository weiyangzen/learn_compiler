# Research: sources/binutils-gdb/sim/testsuite/or1k/or1k-asm.h

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/or1k-asm.h`
- Purpose/config: delay-slot abstraction header. It defines `OR1K_DELAYED` and `OR1K_DELAYED_NOP` differently for `__OR1K_NODELAY__`, `__OR1K_DELAY__`, and `__OR1K_DELAY_COMPAT__`, and errors out if none is set.
- Key symbols/deps/integration/risks: this header controls the emitted instruction order for virtually every branch/jump helper in the OR1K suite. High integration importance: wrong compile-time mode changes control-flow semantics across the whole testsubset.
