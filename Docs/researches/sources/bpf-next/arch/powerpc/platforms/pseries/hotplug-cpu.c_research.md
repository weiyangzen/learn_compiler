# Research: sources/bpf-next/arch/powerpc/platforms/pseries/hotplug-cpu.c

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/hotplug-cpu.c`
- Purpose: CPU hotplug and DLPAR CPU add/remove support for pSeries, including RTAS stop-self handling, OF reconfig notifications, CPU ID allocation for newly added SMT groups, and manual probe/release hooks.
- Important symbols/config: `find_cpu_id_range()` preserves contiguous sibling CPU IDs; `node_recorded_ids_map[]` tracks IDs previously associated with NUMA nodes. Runtime offlining path is `pseries_cpu_disable()` + `pseries_cpu_offline_self()` + `pseries_cpu_die()`.
- Dependencies/integration: tied to RTAS stop/query tokens, XICS/XIVE teardown, OF reconfig notifiers, DLPAR connector parsing, CPU device online/offline, NUMA updates, and `smp_ops` callbacks installed by `pseries_cpu_hotplug_init()`.
- Risks/study notes: CPU addition/removal coordinates multiple representations: present mask, PACA hard IDs, NUMA lookup, OF tree, and DRC state. Removal explicitly refuses the last online CPU. Several rollback paths reacquire DRC or re-online CPUs to recover partial failures.
