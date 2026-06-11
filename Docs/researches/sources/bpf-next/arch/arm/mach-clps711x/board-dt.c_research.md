# Research: sources/bpf-next/arch/arm/mach-clps711x/board-dt.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-clps711x/board-dt.c`
- Purpose and role: CLPS711X DT machine bringup with static IO mapping, ID harvesting, cpuidle resource registration, and restart.
- Key symbols/config: fixed mapping at `0xfeff4000`, register offsets for `UNIQID`/`RANDID*`/`SYSFLG1`, `clps711x_init()`, `clps711x_restart()`, and `clps711x_cpuidle_res`.
- Dependencies, risks, study notes: reads hardware IDs directly from the fixed map and feeds them into entropy/system identity. Restart is just `soft_restart(0)`, so board-specific reset hardware is not used here.
