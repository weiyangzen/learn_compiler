# Research: sources/binutils-gdb/sim/testsuite/or1k/sub.S

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/sub.S`
- Purpose/config: regression for `l.sub`, focused on carry vs overflow semantics across signed/unsigned-looking operand pairs and range exceptions when overflow trapping is enabled. Like other arithmetic suites, output is structured diagnostic data.
- Key symbols/deps/integration/risks: uses the common `TEST_INST_FF_I32_I32` helper and a range-exception handler that patches the trapping instruction. High study value because subtraction flag semantics are subtle and the comments document intended behavior case by case.
