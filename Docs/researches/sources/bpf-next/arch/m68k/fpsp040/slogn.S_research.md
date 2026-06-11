# Research: sources/bpf-next/arch/m68k/fpsp040/slogn.S

Source group: `group-000755-c3af2beb39ce`
Grouped report: `Docs/researches/groups/group-000755-c3af2beb39ce_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/slogn.S`
- Purpose: main natural-log and `log1p` implementation, including denormal handling.
- Important symbols: `slogn`, `slognd`, `slognp1`, `slognp1d`, coefficient tables `LOGA*`, `LOGB*`, large `LOGTBL`, bounds `BOUNDS1/2`, scratch aliases `ADJK`, `X`, `F`, `KLOG2`, `SAVEU`.
- Dependencies: external `t_frcinx`, `t_extdnrm`, `t_operr`, `t_dz`; uses `fpsp.h` scratch frame heavily and saved FPCR in `d1`.
- Integration role: core log engine used directly and by `slog2`, `slog10`, `satanh`. It supports near-1 polynomial expansions, table-driven general reduction, and careful `log1p` handling to preserve small-argument accuracy.
- Risks: denormal normalization manually reconstructs a normalized surrogate and tracks exponent adjustment in `ADJK`; `log1p` has multiple careful branches to avoid cancellation, and those branches depend on compact-format comparisons.
- Study notes: this is another central numerical kernel. The distinction between “near 1” odd-polynomial path and general table-driven `log(F)+log(1+u)` path is the key structural idea.
