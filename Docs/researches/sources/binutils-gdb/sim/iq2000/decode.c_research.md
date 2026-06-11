# Research: sources/binutils-gdb/sim/iq2000/decode.c

Source group: `group-000618-c66c546423f2`
Grouped report: `Docs/researches/groups/group-000618-c66c546423f2_research.md`

## `sources/binutils-gdb/sim/iq2000/decode.c`
- Purpose: generated instruction decoder for `iq2000bf`, mapping raw instruction words to `IDESC` entries and filling `ARGBUF` operand fields.
- Key symbols: `iq2000bf_insn_sem[]` maps ISA instructions to internal instruction numbers and semantic formats; `iq2000bf_init_idesc_table` initializes static `iq2000bf_insn_data`; `iq2000bf_decode` is a large switch tree on opcode/subopcode bits, followed by `extract_sfmt_*` blocks that write operands into `abuf->fields`.
- Dependencies/integration: depends on `sim-main.h`, `sim-assert.h`, `cgen-mem.h`, `cgen-ops.h`, plus types/macros from generated headers; feeds the execution engine and profiling/model code.
- Risks: decoder is table-generated and branchy but intentionally static; semantic formats frequently share backing structs (`sfmt_mrgb`, `sfmt_ram`, `sfmt_bbi`, etc.), so field naming must match consumers exactly; unrecognized patterns fall back to `X_INVALID`.
- Study notes: read this in two passes: first the `insn_sem` table for supported ISA coverage, then the main `switch` and the matching `extract_sfmt_*` blocks for operand packing.
