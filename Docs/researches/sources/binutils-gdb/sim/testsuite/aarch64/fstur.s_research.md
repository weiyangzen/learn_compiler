# Research: sources/binutils-gdb/sim/testsuite/aarch64/fstur.s

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/fstur.s`
Purpose: tests unscaled-offset FP load/store instructions `ldur/stur` for scalar single/double and vector quad variants.

Important symbols/configuration:
- Uses offsets `#255` and `#-256` to exercise full signed immediate range edges.
- Copies loaded value into temporary storage and compares raw memory words.

Dependencies:
- Requires correct unscaled address calculation, sign-extended offsets, and full-width FP/vector memory transfer.

Integration role:
- Regression for FP/SIMD memory-access decoding and addressing.

Risks:
- Tests aligned accesses only.
- Memory-copy style oracle checks data preservation, not direct register bit patterns after load.

Study notes:
- Good address-generation test because it explicitly biases base registers before `ldur/stur`.
