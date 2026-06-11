# Research: sources/bpf-next/drivers/cpuidle/dt_idle_genpd.h

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/cpuidle/dt_idle_genpd.h`
- Purpose: Public header for the DT genpd idle helpers with no-op stubs when `CONFIG_DT_IDLE_GENPD` is disabled.
- Important symbols/config: prototypes for `dt_idle_pd_alloc/free`, topology add/remove, and CPU attach/detach.
- Dependencies: consumed by cpuidle drivers that optionally integrate generic PM domains.
- Integration role: keeps call sites simple across config combinations.
- Risks/study notes: stub mode returns `NULL` or `0`, so callers must treat missing genpd support as “feature absent” rather than “hard failure”.
