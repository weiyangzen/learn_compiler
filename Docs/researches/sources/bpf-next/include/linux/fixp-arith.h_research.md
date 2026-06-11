# Research: sources/bpf-next/include/linux/fixp-arith.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/fixp-arith.h`
- Purpose: simple fixed-point trig/interpolation helpers using a precomputed degree-based sine table.
- Important symbols:
  - `sin_table[]` for 0..90 degrees.
  - `__fixp_sin32()`, `fixp_sin32()`, `fixp_cos32()`.
  - 16-bit derived macros `fixp_sin16/cos16`.
  - Radian/interpolated variant `fixp_sin32_rad()` and `fixp_cos32_rad()`.
  - Generic `fixp_linear_interpolate()`.
- Dependencies: `BUG_ON`, `div_s64`, integer types.
- Integration role: lightweight math utility for kernel subsystems that cannot or should not use floating point.
- Risks: `fixp_sin32_rad()` takes `u32 radians` yet normalizes with signed-style modulo math; callers must supply sane nonzero `twopi`. `BUG_ON(twopi > 1 << 18)` enforces hard bounds rather than returning errors.
- Study notes: precision/overflow commentary is in the header; function design favors determinism and cheap integer math over generality.
