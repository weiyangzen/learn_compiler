# Research: sources/bpf-next/include/linux/cordic.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/cordic.h`
Purpose: fixed-point CORDIC API for computing I/Q coordinates from an angle.

- Important symbols: scaling constants (`CORDIC_ANGLE_GEN`, `CORDIC_PRECISION_SHIFT`, `CORDIC_NUM_ITER`), fixed/floating conversion macros (`CORDIC_FIXED`, `CORDIC_FLOAT`), `struct cordic_iq`, `cordic_calc_iq()`.
- Dependencies: integer types only.
- Integration role: math utility interface for drivers/subsystems needing lightweight sine/cosine-style fixed-point results.
- Risks: API is fixed-point and range-limited to `[-180, 180]` degrees per comment; callers must understand scaling by `2^16`.
- Study notes: `cordic_calc_iq()` returns a struct by value; the comment’s stale `@coord` wording suggests interface/docs evolved.
