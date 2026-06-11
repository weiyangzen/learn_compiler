# Research: sources/binutils-gdb/sim/common/sim-fpu.h

Source group: `group-000601-214b9dca69e1`
Grouped report: `Docs/researches/groups/group-000601-214b9dca69e1_research.md`

## `sources/binutils-gdb/sim/common/sim-fpu.h`
- Purpose: public interface for the simulator’s software floating-point layer, using an internal unpacked `sim_fpu` representation instead of host FP hardware for portability/correctness.
- Important symbols: `sim_fpu_class`, `sim_fpu_round`, `sim_fpu_denorm`, `sim_fpu_status`, `sim_fpu_mode`, global state `_sim_fpu`, constants like `sim_fpu_zero`/`sim_fpu_qnan`, and the large API surface for packing/unpacking, arithmetic, comparisons, classification, and int/FP conversion.
- Configuration/dependencies: relies on `INLINE_SIM_FPU` from the inline framework; behavior changes with `WITH_TARGET_FLOATING_POINT_BITSIZE`, `SIM_FPU_INLINE`, `WITH_FPU_CONVERSION`, and global mode bits like `quiet_nan_inverted`.
- Integration role: central ABI for target simulators that need exact IEEE-ish semantics, NaN policy control, and target-width-specific helpers via `sim_fpu_tofp`/`sim_fpu_fpto`.
- Risks: comments say status handling is still evolving; `_sim_fpu` is global rather than per-CPU; denorm and NaN semantics are intentionally nuanced and architecture-sensitive.
- Study notes: read this together with `sim-inline.h` to understand when prototypes become inline definitions, and with `sim-fpu.c` for the real semantics.
