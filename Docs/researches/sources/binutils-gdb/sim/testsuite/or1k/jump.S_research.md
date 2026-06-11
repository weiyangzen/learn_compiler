# Research: sources/binutils-gdb/sim/testsuite/or1k/jump.S

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/jump.S`
- Purpose/config: register-indirect jump regression for `l.jalr` and `l.jr`, including an invalid use of `r9` as destination. It hand-assembles the opcode word to bypass assembler operand checks.
- Key symbols/deps/integration/risks: local `TEST_JUMP` macro fabricates the instruction word and reports whether control reached the target and whether an exception handler patched the instruction. This is simulator/decoder focused; unaligned-target cases are explicitly deferred because the sim lacks unaligned access support.
