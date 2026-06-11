# Research: sources/bpf-next/arch/m68k/fpsp040/ssinh.S

Source group: `group-000756-3aebb99b2787`
Grouped report: `Docs/researches/groups/group-000756-3aebb99b2787_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/ssinh.S`
Implements `ssinh`/`ssinhd` with three regions: ordinary `expm1`-based evaluation, a scaled large-argument path using `setox`, and direct overflow handoff to `t_ovfl`. Important constants are `T1`/`T2` for `16381*log(2)` splitting; it depends on `setoxm1`, `setox`, `t_extdnrm`, and `t_frcinx`, and the main thing to study is how sign is reintroduced via single-precision scale factors while avoiding premature overflow.
