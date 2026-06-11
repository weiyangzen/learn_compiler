# Research: sources/bpf-next/lib/math/cordic.c

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/math/cordic.c`
- Purpose: fixed-point CORDIC implementation to compute I/Q coordinates for an input angle.
- Important symbols/configuration: `arctan_table[]` stores precomputed rotation steps; exported API is `cordic_calc_iq(s32 theta)` returning `struct cordic_iq`; uses `CORDIC_FIXED`, `CORDIC_FLOAT`, `CORDIC_NUM_ITER`, and `CORDIC_ANGLE_GEN` from `<linux/cordic.h>`.
- Dependencies: Linux module/export framework plus fixed-point constants/macros from the public header.
- Integration role: reusable math helper for consumers that need trig-like rotation without floating point.
- Risks/study notes: angle normalization around `[-180, 180]` and quadrant folding are easy to get wrong when auditing behavior; output precision is bounded by the hardcoded iteration count and lookup table length.
