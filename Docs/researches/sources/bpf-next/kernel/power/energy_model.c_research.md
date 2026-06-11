# Research: sources/bpf-next/kernel/power/energy_model.c

Source group: `group-003923-4f790ff763ce`
Grouped report: `Docs/researches/groups/group-003923-4f790ff763ce_research.md`

## `sources/bpf-next/kernel/power/energy_model.c`
- Purpose: energy-model registration, update, debugfs exposure, CPU-capacity adjustment, and netlink-visible performance-domain management.
- Important symbols: `em_dev_register_perf_domain()`, `em_dev_register_pd_no_update()`, `em_dev_unregister_perf_domain()`, `em_dev_update_perf_domain()`, `em_dev_update_chip_binning()`, `em_update_performance_limits()`, `for_each_em_perf_domain()`, `em_perf_domain_get_by_id()`.
- Data model: each `em_perf_domain` has an ID, optional CPU mask, flags, min/max allowed perf-state indexes, and an RCU-protected `em_perf_table` with kref-based lifetime.
- Dependencies: CPUFreq, OPP power calculation, scheduler energy rebuild, debugfs, IDA/list management, mutexes, RCU, and the optional EM netlink layer for notifications and lookup.
- Integration role: central EM registry for both scheduler/power decisions and userspace introspection. CPU domains get extra handling for capacity normalization and inefficient-frequency propagation into CPUFreq policy state.
- Risks and study notes: lock ordering matters: comments explicitly forbid taking `em_pd_mutex` while holding `em_pd_list_mutex`. Runtime table updates are RCU-swapped and refcounted, so stale readers remain valid. Non-CPU devices can unregister; CPU-device EMs are intentionally not unregistered here.
