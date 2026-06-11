# Research: sources/bpf-next/drivers/cpufreq/cpufreq_governor_attr_set.c

Source group: `group-001216-458dfd6aba60`
Grouped report: `Docs/researches/groups/group-001216-458dfd6aba60_research.md`

## `sources/bpf-next/drivers/cpufreq/cpufreq_governor_attr_set.c`
- Purpose: shared sysfs attribute-set backing for governor tunables.
- Important symbols: `governor_sysfs_ops`, `gov_attr_set_init/get/put()`, `governor_show()`, `governor_store()`.
- Dependencies: `struct gov_attr_set`/`struct governor_attr` from cpufreq headers, kobject lifetime, per-attribute-set `update_lock`.
- Integration role: allows one tunables kobject to be shared across multiple policies or to be per-policy depending on driver/core policy. DBS governors plug this into `dbs_data->attr_set`.
- Risks: lifetime is reference-count-like but manual. `usage_count` gates writes and determines when `kobject_put()` happens; mispaired `get/put` would break sysfs lifetime. `governor_store()` returns `-EBUSY` once usage hits zero.
- Study notes: this file is small but central for understanding why governor tunables can be global on some platforms and per-policy on others.
