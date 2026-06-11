# Research: sources/bpf-next/arch/m68k/fpsp040/stanh.S

Source group: `group-000756-3aebb99b2787`
Grouped report: `Docs/researches/groups/group-000756-3aebb99b2787_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/stanh.S`
Implements `stanh`/`stanhd` with small, medium, and saturating-large regimes: `expm1(2|x|)` for the core path, `exp(2|x|)` for moderate large inputs, and `sgn - sgn*eps` for huge inputs. Key configuration is `BOUNDS1`, `SGN`, `V`, and the manual exponent bump used to form `2|x|`; it integrates with `setoxm1`, `setox`, and `t_frcinx`, and the study focus should be on sign encoding via raw exponent words and the threshold split at `(5/2)log2` and `50log2`.
