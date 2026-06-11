# Research: sources/binutils-gdb/sim/igen/gen-model.h

Source group: `group-000617-55aa1132e5f6`
Grouped report: `Docs/researches/groups/group-000617-55aa1132e5f6_research.md`

## `sources/binutils-gdb/sim/igen/gen-model.h`
- Purpose: declares the model generator stubs.
- Important symbols: `gen_model_h`, `gen_model_c`.
- Dependencies/config: uses `lf` and `insn_table`.
- Integration role: lets `igen.c` compile while model generation remains a stub.
- Risks/study notes: header stability hides that the implementation is effectively disabled.
