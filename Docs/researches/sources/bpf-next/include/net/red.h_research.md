# Research: sources/bpf-next/include/net/red.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/red.h`
- Purpose: inline-heavy implementation support for RED/A-RED queue management, including parameter/state structs and core calculations.
- Important symbols: `struct red_parms`, `struct red_vars`, `struct red_stats`; helpers for `red_set_parms`, `red_calc_qavg*`, `red_action`, `red_adaptative_algo`, and flag parsing/validation.
- Dependencies: qdisc timing/types, ECN, DS field helpers, reciprocal division, random numbers.
- Integration role: qdisc implementations use these helpers to compute average queue size, drop/mark probabilities, idle decay, and adaptive max-P tuning.
- Risks/study notes: arithmetic is fixed-point and parameter-sensitive; comments explicitly describe divisionless approximations; flag validation enforces `NODROP` only with ECN.
