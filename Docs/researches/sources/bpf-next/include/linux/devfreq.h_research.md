# Research: sources/bpf-next/include/linux/devfreq.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/devfreq.h`
- Purpose: main public API and data model for generic non-CPU DVFS.
- Important symbols/config: governor names; transition notifier constants; `struct devfreq_dev_profile`, `struct devfreq`, `struct devfreq_stats`, `struct devfreq_simple_ondemand_data`, `struct devfreq_passive_data`; add/remove/suspend/resume/update APIs; OPP/notifier integration.
- Dependencies/integration: deeply tied to the driver core (`struct device`), OPP, PM QoS, delayed work, thermal cooling, notifiers, and optional DT-based devfreq discovery.
- Risks/study notes: `struct devfreq` is mutex-protected; governors accessing it outside their callback context must lock it explicitly. Passive governor data has core-owned fields (`this`, `nb`, `cpu_data_list`) that callers must not initialize manually. Disabled-config stubs often return success-ish values (`0`) for unregister/suspend paths but error pointers for creation, so feature probing must be careful.
