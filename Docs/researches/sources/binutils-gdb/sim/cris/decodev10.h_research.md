# Research: sources/binutils-gdb/sim/cris/decodev10.h

Source group: `group-000605-e5e9c27ec780`
Grouped report: `Docs/researches/groups/group-000605-e5e9c27ec780_research.md`

## `sources/binutils-gdb/sim/cris/decodev10.h`
Generated public decode interface for the same `crisv10f` target. It declares the decoder/init entry points, the instruction and semantic-format enums that index generated tables, and external model/profiling hooks used by the simulator backend.

Important symbols/configuration:
- Entry points: `crisv10f_decode`, `crisv10f_init_idesc_table`, `crisv10f_sem_init_idesc_table`, `crisv10f_semf_init_idesc_table`.
- `CRISV10F_INSN_TYPE`: exhaustive enum of decoded instructions, including virtual instructions (`X_INVALID`, `X_AFTER`, `X_BEFORE`, chaining markers) and ending with `CRISV10F_INSN__MAX` for table sizing.
- `CRISV10F_SFMT_TYPE`: enum of semantic field layouts used by decode/extract code.
- Model hooks: `crisv10f_model_crisv10_u_*` function-unit handlers and `crisv10f_model_insn_before/after` profiling callbacks.

Dependencies and integration:
- Relies on externally defined simulator types like `SIM_CPU`, `IDESC`, `IADDR`, `CGEN_INSN_WORD`, and `ARGBUF`.
- Enum values are not just labels; `decodev10.c` indexes arrays with them, so order is part of the generated ABI between decode, semantics, and profiling code.
- The declared `sem_init`/`semf_init` functions indicate separate initialization of semantic function pointers beyond base descriptor setup.

Risks:
- Reordering or hand-editing enums would break descriptor-table indexing and semantic dispatch.
- External hook prototypes must remain signature-compatible with generated callers.
- Because this is generated, downstream code should treat it as a synchronized artifact with `decodev10.c`, not an independently maintainable interface.

Study notes:
- `CRISV10F_INSN__MAX` is the authoritative size constant for descriptor tables.
- The distinction between instruction enums and semantic-format enums matters: many instructions map to the same `SFMT`, which explains the heavy extractor reuse in the C file.
- The virtual instruction entries are simulator plumbing, not ISA opcodes, but they participate in the same descriptor/index scheme.
