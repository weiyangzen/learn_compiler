# Research: sources/bpf-next/kernel/sched/sched-pelt.h

Source group: `group-003934-f373168ff8fe`
Grouped report: `Docs/researches/groups/group-003934-f373168ff8fe_research.md`

## `sources/bpf-next/kernel/sched/sched-pelt.h`
Purpose: generated constant table/header for PELT decay math.

Important symbols/configuration:
- `runnable_avg_yN_inv[]`: 32-entry lookup table of fixed-point inverse decay coefficients.
- `LOAD_AVG_PERIOD 32`
- `LOAD_AVG_MAX 47742`

Dependencies:
- Included by `pelt.h`; consumed by `pelt.c`’s `decay_load()`.

Integration role:
- Encodes the precomputed constants needed for constant-time decay without runtime exponentiation.
- Marked generated and not to be edited manually.

Risks:
- Any mismatch between generator assumptions and consumers would corrupt scheduler load tracking.
- Because it is generated, manual edits would likely be overwritten or become inconsistent with documentation/tooling.

Study notes:
- This file is pure data/config for PELT math; all behavioral meaning comes from `pelt.c`/`pelt.h`.
