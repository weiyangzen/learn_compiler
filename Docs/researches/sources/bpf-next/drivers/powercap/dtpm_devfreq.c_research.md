# Research: sources/bpf-next/drivers/powercap/dtpm_devfreq.c

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/powercap/dtpm_devfreq.c`
- Purpose/integration: devfreq DTPM backend using Energy Model and devfreq statistics; registers a leaf per matched devfreq device-node and applies caps through `DEV_PM_QOS_MAX_FREQUENCY`.
- Key points/risks: `get_pd_power_uw()` normalizes `devfreq->last_status` busy/total time into a 1024-based load factor and scales the matching EM state power; `update_pd_power_uw()` derives min/max directly from the EM table. Setup will auto-register an EM via `dev_pm_opp_of_register_em()` if missing, but failure there silently causes the DTPM branch to be skipped by higher-level hierarchy creation.
