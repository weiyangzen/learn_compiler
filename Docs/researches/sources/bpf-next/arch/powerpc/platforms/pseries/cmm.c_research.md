# Research: sources/bpf-next/arch/powerpc/platforms/pseries/cmm.c

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/cmm.c`
- Purpose: Collaborative Memory Manager balloon driver for PowerVM shared-memory LPARs. Periodically reads hypervisor loan requests, loans/frees pages, exposes sysfs state, and reacts to OOM, reboot, and memory-hotplug events.
- Important symbols/config: module params govern polling, hotplug delay, OOM reclaim size, minimum retained memory, debug, disable, and simulation. Core state is `loaned_pages`, `loaned_pages_target`, `oom_freed_pages`, `b_dev_info`, and `cmm_thread_ptr`.
- Dependencies/integration: uses `h_get_mpp`, `plpar_hcall_norets(H_PAGE_INIT, ...)`, balloon helpers, OOM/reboot/memory notifiers, and a dedicated `cmm` sysfs subsystem. Optional migration hook is enabled with `CONFIG_BALLOON_MIGRATION`.
- Risks/study notes: page-state transitions attempt rollback on partial failures but ignore some restore errors. Thread logic deliberately suspends around hotplug by mutex/flag coordination. Simulation mode bypasses firmware and adds an extra writable sysfs target, useful for study/testing.
