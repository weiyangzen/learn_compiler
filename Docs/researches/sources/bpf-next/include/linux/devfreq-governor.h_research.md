# Research: sources/bpf-next/include/linux/devfreq-governor.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/devfreq-governor.h`
- Purpose: internal governor-side header for devfreq policies.
- Important symbols/config: governor event constants (`DEVFREQ_GOV_START`, etc.), feature flags (`IMMUTABLE`, `IRQ_DRIVEN`), sysfs attribute flags, `struct devfreq_governor`, and core monitor helpers (`devfreq_monitor_start/stop/...`).
- Dependencies/integration: sits between `devfreq` core and governor implementations; depends on `struct devfreq` and device profiles from `devfreq.h`.
- Risks/study notes: comments state callbacks run with `devfreq->lock` held, so governor code must avoid lock inversions or sleeping assumptions. `devfreq_update_stats()` here is a thin inline that fails if the profile lacks `get_dev_status`.
