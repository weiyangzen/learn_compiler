# Research: sources/binutils-gdb/sim/testsuite/or1k/flag.S

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/flag.S`
- Purpose/config: dedicated correctness matrix for all `l.sf*` compare/set-flag instructions, both register and immediate forms, across signed and unsigned interpretations. It exits only on first failure.
- Key symbols/deps/integration/risks: local macros like `SHOULD_BE_LESS_THAN_SIGNED`, `SHOULD_BE_EQUAL_I`, `SHOULDNT_BE_SET` encode expected `SPR_SR_F` behavior; constants document tricky immediate sign-extension cases (`0x8000`, `0xffff`). Integration role is compare/flag semantics; this is a high-study-value file because it documents intended ordering rules very explicitly.
