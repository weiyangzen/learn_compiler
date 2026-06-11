# Research: sources/bpf-next/lib/math/lcm.c

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/math/lcm.c`
- Purpose: lowest-common-multiple helpers.
- Important symbols/configuration: `lcm()` uses `(a / gcd(a, b)) * b`; `lcm_not_zero()` falls back to the non-zero operand if the normal LCM result is zero.
- Dependencies: `gcd()` and export support.
- Integration role: thin arithmetic convenience wrapper on top of GCD.
- Risks/study notes: no overflow protection in the multiplication step; `lcm_not_zero()` intentionally changes zero-result behavior and is not a pure mathematical LCM.
