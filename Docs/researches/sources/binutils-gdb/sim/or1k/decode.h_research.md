# Research: sources/binutils-gdb/sim/or1k/decode.h

Source group: `group-000633-e43abdb75947`
Grouped report: `Docs/researches/groups/group-000633-e43abdb75947_research.md`

## `sources/binutils-gdb/sim/or1k/decode.h`
- Purpose: generated public interface for the OR1K decoder layer. It exposes decode/init entry points and defines the instruction and semantic-format enums consumed by decoder, semantics, and model code.
- Important symbols: `or1k32bf_decode`, `or1k32bf_init_idesc_table`, `or1k32bf_sem_init_idesc_table`, `or1k32bf_semf_init_idesc_table`; `OR1K32BF_INSN_TYPE` enumerates every decoded instruction plus virtual instructions and sentinel `OR1K32BF_INSN__MAX`; `OR1K32BF_SFMT_TYPE` enumerates operand layouts.
- Dependencies: depends on types like `IDESC`, `SIM_CPU`, `IADDR`, `CGEN_INSN_WORD`, and `ARGBUF` being defined before inclusion. Also declares model hooks `or1k32bf_model_or1200_u_exec`, `or1k32bf_model_or1200nd_u_exec`, and before/after profiling callbacks.
- Integration role: provides the shared ABI between generated decode code, generated semantics, model timing/execution code, and simulator core. The enum values are especially critical because `decode.c` indexes static tables directly by `OR1K32BF_INSN_TYPE`.
- Risks: enum ordering is effectively binary-contract-like inside generated code; inserting/reordering values would break descriptor indexing and switch targets. The presence of separate semantic init functions implies multiple execution modes that must stay aligned with the same instruction numbering.
- Study notes: compare the instruction enum against `or1k32bf_insn_sem[]` in `decode.c`; compare the semantic-format enum against the `extract_sfmt_*` labels to see which formats are unique versus reused.
