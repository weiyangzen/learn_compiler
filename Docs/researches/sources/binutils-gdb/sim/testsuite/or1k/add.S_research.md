# Research: sources/binutils-gdb/sim/testsuite/or1k/add.S

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/add.S`
- Purpose/config: comprehensive OpenRISC add-family regression for `l.add`, `l.addc`, `l.addi`, `l.addic`, including carry/overflow behavior and range exceptions when `SPR_SR_OVE` is enabled. Output is a structured report stream, not just pass/fail.
- Key symbols/deps/integration/risks: depends on `or1k-asm-test-helpers.h` macros like `TEST_INST_FF_I32_I32/I16`, and defines a range-exception handler that patches the faulting instruction to `l.nop`. Integration role is ALU/status-register conformance; risk is that exception verification is indirect and assumes patch-and-retry semantics.
