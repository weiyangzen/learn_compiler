# Research: sources/binutils-gdb/sim/testsuite/or1k/xor.S

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/xor.S`
- Purpose/config: logical XOR regression for `l.xor` and `l.xori`, again with `SPR_SR_OVE` set to prove logical instructions do not spuriously trap. Operand choices mirror the `and`/`or` suites.
- Key symbols/deps/integration/risks: depends on generic instruction helpers and output diffing. Immediate cases also expose operand-width/sign-extension behavior in the encoded instruction path.
