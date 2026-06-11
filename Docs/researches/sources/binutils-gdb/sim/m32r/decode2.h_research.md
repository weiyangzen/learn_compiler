# Research: sources/binutils-gdb/sim/m32r/decode2.h

Source group: `group-000621-87c6b3f64979`
Grouped report: `Docs/researches/groups/group-000621-87c6b3f64979_research.md`

## `sources/binutils-gdb/sim/m32r/decode2.h`
- Purpose: public decode and execution-model interface for `m32r2f`.
- Important symbols: `m32r2f_decode`, `m32r2f_init_idesc_table`, semantic init hooks, large `M32R2F_INSN_TYPE` enum including ordinary, `PAR_*`, and `WRITE_*` pseudo-instructions, and `M32R2F_SFMT_TYPE`.
- Dependencies: same simulator core types as `decode.h`; function-unit hooks are family/model-specific (`m32r2f_model_m32r2_*`).
- Integration role: defines the enum namespace used by `decode2.c`’s descriptor table and by the model timing/profiling infrastructure. The appended `PAR_*` and `WRITE_*` values are central to the dual-issue writeback pipeline.
- Risks: the enum is very large and structurally significant; accidental reordering or partial regeneration would invalidate the descriptor and timing table layout.
- Study notes: compared with `decode.h`, this header shows the architectural jump from single-path decode to staged parallel execution. The function-unit set remains similar, but the instruction enum now explicitly includes internal scheduling artifacts.
