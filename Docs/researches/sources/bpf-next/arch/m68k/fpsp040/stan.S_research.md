# Research: sources/bpf-next/arch/m68k/fpsp040/stan.S

Source group: `group-000756-3aebb99b2787`
Grouped report: `Docs/researches/groups/group-000756-3aebb99b2787_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/stan.S`
Implements `stan`/`stand` with the same two-tier argument reduction strategy as `ssin.S`, then evaluates `tan(r)` or `-cot(r)` through a rational approximation using `TANP*`/`TANQ*`. It depends on the local `PITBL`, `TWOBYPI`, `fpsp.h`, and `t_frcinx`/`t_extdnrm`; the risky points are the parity extraction from the reduced-argument index, the reciprocal path in `NODD`, and the duplicated `REDUCEX` machinery that must preserve remainder accuracy.
