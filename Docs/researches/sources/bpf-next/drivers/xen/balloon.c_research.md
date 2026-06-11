# Research: sources/bpf-next/drivers/xen/balloon.c

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/xen/balloon.c`
- Purpose: full Xen balloon driver handling memory giveback/claim, optional hotplug of additional memory, and export of ballooned pages to other subsystems.
- Important symbols/config: global `balloon_stats`, state machine `BP_*`, worker thread `balloon_thread()`, page list management (`balloon_append()/retrieve()`), Xen reservation helpers `increase_reservation()/decrease_reservation()`, optional hotplug path under `CONFIG_XEN_BALLOON_MEMORY_HOTPLUG`, and exported APIs `balloon_set_new_target()`, `xen_alloc_ballooned_pages()`, `xen_free_ballooned_pages()`.
- Dependencies/integration: deep ties to Xen hypercalls, p2m management, Linux memory hotplug, online-page callbacks, sysctl under `xen/balloon`, and boot-time Xen memory accounting (`xen_extra_mem`, `xen_released_pages`, `xen_unpopulated_pages`).
- Risks: concurrency/state is complex; correct accounting of `current_pages`, `target_pages`, `target_unpopulated`, `total_pages`, and ballooned page counts is essential; hotplug path intentionally drops `balloon_mutex` around `add_memory_resource()` to avoid deadlock; underflow checks lead to warnings or boot failure.
- Study notes: follow three layers separately: page list bookkeeping, hypervisor reservation changes, and hotplug expansion. `balloon_wait_finish()` shows boot-time dependency on initial deflation completing.
