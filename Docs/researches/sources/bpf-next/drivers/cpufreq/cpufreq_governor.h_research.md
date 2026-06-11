# Research: sources/bpf-next/drivers/cpufreq/cpufreq_governor.h

Source group: `group-001216-458dfd6aba60`
Grouped report: `Docs/researches/groups/group-001216-458dfd6aba60_research.md`

## `sources/bpf-next/drivers/cpufreq/cpufreq_governor.h`
- Purpose: shared DBS governor ABI/header.
- Important symbols: `struct dbs_data`, `struct policy_dbs_info`, `struct cpu_dbs_info`, `struct dbs_governor`, helper macros `gov_show_one*`, `gov_attr_*`, `CPUFREQ_DBS_GOVERNOR_INITIALIZER`.
- Dependencies: cpufreq core types, scheduler cpufreq hooks, sysfs governor attribute machinery, irq_work/workqueue/atomic/mutex primitives.
- Integration role: defines the contract between generic DBS code and individual governors. `ondemand` and `conservative` extend `policy_dbs_info` with governor-specific state via embedding.
- Risks: the header encodes concurrency expectations in field layout/comments rather than type system. `policy->governor_data` is assumed to point to a governor-specific wrapper containing `policy_dbs_info` as the first-class embedded member.
- Study notes: understanding `dbs_governor` explains why governors only need a few callbacks; everything else comes from `CPUFREQ_DBS_GOVERNOR_INITIALIZER`.
