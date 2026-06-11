# Research: sources/binutils-gdb/sim/frv/decode.h

Source group: `group-000612-4a3475ae4c9b`
Grouped report: `Docs/researches/groups/group-000612-4a3475ae4c9b_research.md`

## `sources/binutils-gdb/sim/frv/decode.h`
Machine-generated CGEN interface for FR-V instruction decode and per-CPU execution modeling. It declares the decode entrypoints (`frvbf_decode`, `frvbf_init_idesc_table`, semantic init variants), the full instruction enum `FRVBF_INSN_TYPE`, and semantic-format enum `FRVBF_SFMT_TYPE`, which together form the ABI between generated decode tables, semantic functions, and profiling/model code.

Important symbols are the huge instruction enum, the semantic-format enum used to classify operand layouts, and the many `frvbf_model_*` function prototypes. Those model hooks are split by machine family (`fr400`, `fr450`, `fr500`, `fr550`, `tomcat`, `simple`) and operation class (integer, branch, float, media, cache ops, etc.), showing that timing/resource scheduling is architecture-specific even when decode is shared.

Dependencies are implicit on CGEN types such as `SIM_CPU`, `IDESC`, `ARGBUF`, `CGEN_INSN_WORD`, and `INT`, plus user-written model functions implemented elsewhere. Integration-wise this header is the generated contract consumed by the simulator loop, semantic execution, and profiling passes. Main risk is maintenance drift: because it is generated, manual edits are unsafe, enum ordering is semantically important, and any out-of-sync user-written model implementation would break decode/model coupling. Study note: read this as an index of supported FR-V ISA surface and modeled execution resources, not as behavior logic.
