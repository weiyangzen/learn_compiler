# Research: sources/bpf-next/lib/math/rational.c

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/math/rational.c`
- Purpose: best rational approximation under numerator/denominator bounds using continued fractions.
- Important symbols/configuration: exported `rational_best_approximation()` maintains convergents/semi-convergents and clamps to `max_numerator`/`max_denominator`.
- Dependencies: kernel `min()`, limits, export/module support.
- Integration role: helper for hardware configuration problems that need bounded register-friendly fractional approximations.
- Risks/study notes: the tie-break logic when bounds are exceeded is subtle; this is approximation logic, not exact fraction reduction.
