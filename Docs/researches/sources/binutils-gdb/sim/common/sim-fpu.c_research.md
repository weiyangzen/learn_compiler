# Research: sources/binutils-gdb/sim/common/sim-fpu.c

Source group: `group-000600-fbec077559ec`
Grouped report: `Docs/researches/groups/group-000600-fbec077559ec_research.md`

## `sources/binutils-gdb/sim/common/sim-fpu.c`
- Purpose: software IEEE-754-like floating-point implementation used when hardware FP is absent or simulator code wants architecture-independent FP semantics.
- Important symbols: packed/unpacked conversion helpers (`pack_fpu`, `unpack_fpu`), integer conversions (`fpu2i/u`, `i2fpu/u2fpu`), arithmetic ops (`sim_fpu_add/sub/mul/div/rem/sqrt/min/max`), rounding/classification/comparison APIs, and constants like `sim_fpu_zero`, `sim_fpu_qnan`, `sim_fpu_one`.
- Dependencies/integration: built on simulator bit helpers, custom `sim_fpu` types/state from `sim-fpu.h`, and global mode state `_sim_fpu` for NaN and IEEE-754 version behavior.
- Risks: comments explicitly note no full exception-handling or global rounding-mode mechanism; comparisons and host conversions rely on host `double` representation; mode and NaN policy are process-global, not per-simulator.
- Study notes: the implementation keeps an internal normalized fraction with guard bits, then rounds/denormalizes on output; this is the core file to study for target FP instruction emulation semantics.
