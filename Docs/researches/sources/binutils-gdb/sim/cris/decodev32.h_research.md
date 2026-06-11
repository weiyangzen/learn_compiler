# Research: sources/binutils-gdb/sim/cris/decodev32.h

Source group: `group-000606-f1ae2e8a2494`
Grouped report: `Docs/researches/groups/group-000606-f1ae2e8a2494_research.md`

## `sources/binutils-gdb/sim/cris/decodev32.h`
- Purpose: generated public interface for the CRIS v32 decoder, semantic-table initialization, instruction IDs, semantic-format IDs, and performance-model hooks.
- Important symbols: `crisv32f_decode`, `crisv32f_init_idesc_table`, `crisv32f_sem_init_idesc_table`, `crisv32f_semf_init_idesc_table`; enum `CRISV32F_INSN_TYPE`; enum `CRISV32F_SFMT_TYPE`.
- The instruction enum is the ABI between generated decoder, semantic switch, model tables, and descriptor arrays. `CRISV32F_INSN__MAX` sizes tables such as `crisv32f_insn_data`.
- The semantic-format enum names the `ARGBUF` layouts used in `decodev32.c`; many distinct instructions intentionally share one format, which is why format IDs matter separately from instruction IDs.
- Dependencies: relies on simulator core types like `SIM_CPU`, `IADDR`, `CGEN_INSN_WORD`, `ARGBUF`, and `IDESC`, plus externally implemented model functions such as `crisv32f_model_crisv32_u_exec`, `..._u_mem_r`, `..._u_branch`, and trace/profile callbacks.
- Integration role: this header is the contract tying together generated decode code, generated/handwritten semantics, and the profile/timing model. Any consumer must use the exact enum ordering generated here.
- Risks: enum order is semantically significant; stale object files or mismatched generated artifacts would cause descriptor-table and semantic-table skew. The numerous model callback prototypes also imply tight signature compatibility requirements.
