# Research: sources/bpf-next/arch/m68k/fpsp040/ssin.S

Source group: `group-000756-3aebb99b2787`
Grouped report: `Docs/researches/groups/group-000756-3aebb99b2787_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/ssin.S`
Provides `ssin`, `scos`, `ssincos` and denormal entry points, using a fast table-based argument reduction for `|x| < 15π`, a slower multi-step reduction in `REDUCEX`, and separate sine/cosine polynomial kernels (`SINPOLY`, `COSPOLY`, `NODD`, `NEVEN`). Key data are `PITBL`, `TWOBYPI`, `SINA*`, `COSB*`, `ADJN`, and scratch slots like `RPRIME`/`SPRIME`; it integrates with `t_frcinx`, `t_extdnrm`, and `sto_cos`, and the main study risks are quadrant/sign folding via rotated integer `N`, mixed single/double/extended coefficients, and duplicated reduction logic shared with tangent.
