# Research: sources/bpf-next/drivers/cpuidle/governors/Makefile

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/cpuidle/governors/Makefile`
- Purpose: Build selection for cpuidle governor objects.
- Important symbols/config: `CONFIG_CPU_IDLE_GOV_LADDER`, `...MENU`, `...TEO`, `...HALTPOLL`.
- Dependencies: Kconfig controls which governor implementations are linked.
- Integration role: each enabled governor is compiled into the cpuidle subsystem and registers itself via initcall.
- Risks/study notes: no logic here; useful as the manifest of available governors in this subset.
