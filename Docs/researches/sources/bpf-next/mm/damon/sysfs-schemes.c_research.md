# Research: sources/bpf-next/mm/damon/sysfs-schemes.c

Source group: `group-003996-d3ee67334751`
Grouped report: `Docs/researches/groups/group-003996-d3ee67334751_research.md`

## `sources/bpf-next/mm/damon/sysfs-schemes.c`
- Purpose: implements the scheme-oriented portion of the DAMON sysfs tree, including filters, quotas, watermarks, destinations, stats, and tried-region snapshots.
- Important symbols/config: `damon_sysfs_scheme`, `damon_sysfs_scheme_filter`, `damon_sysfs_quotas`, `damos_sysfs_quota_goal`, `damon_sysfs_mk_scheme()`, `damon_sysfs_add_schemes()`, and the string tables for action/filter/quota-goal names.
- Dependencies: DAMON/DAMOS scheme constructors, memcg iteration and path lookup, NUMA IDs, kobject/sysfs infrastructure, and the shared lock from `sysfs-common`.
- Integration role: converts mutable sysfs state into real `struct damos` objects and mirrors runtime stats/effective quotas/tried regions back into sysfs.
- Risks: `damos_sysfs_populate_region_dir()` increments `nr_regions` twice on successful add, so numbering/count tracking deserves scrutiny; `damon_sysfs_mk_scheme()` collapses validation errors into `NULL`, and `damon_sysfs_add_schemes()` then reports `-ENOMEM` for non-OOM failures; many writes only take `mutex_trylock`, so userspace can see `-EBUSY`.
- Study notes: read this in three passes: object tree construction, sysfs-to-DAMOS translation, then runtime back-propagation (`update_stats`, `update_effective_quotas`, `populate_region_dir`).
