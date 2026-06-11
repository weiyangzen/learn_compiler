# Research: sources/bpf-next/arch/powerpc/platforms/pseries/dlpar.c

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/dlpar.c`
- Purpose: dynamic logical partitioning coordinator for memory/CPU/pmem/DT hotplug events and a manual sysfs control path.
- Important symbols/config: `dlpar_configure_connector()` decodes RTAS `configure-connector` output into temporary `device_node`/`property` trees using `struct cc_workarea`; `handle_dlpar_errorlog()` dispatches by `resource`. `queue_hotplug_event()` offloads eventlog handling to an ordered workqueue.
- Dependencies/integration: relies on RTAS work areas/tokens, OF changesets/attach/detach helpers, and subsystem-specific handlers `dlpar_memory()`, `dlpar_cpu()`, `dlpar_hp_pmem()`. `machine_device_initcall(pseries, dlpar_sysfs_init)` exposes a `kernel_kobj` sysfs entry for manual requests.
- Risks/study notes: configure-connector parsing is state-machine-driven and sensitive to firmware return codes like `NEXT_CHILD`, `NEXT_PROPERTY`, `PREV_PARENT`. Temporary DT nodes are manually allocated/freed; attachment failures must preserve ownership discipline. User command parsing accepts only `memory`, `cpu`, and `dt` in this visible code.
