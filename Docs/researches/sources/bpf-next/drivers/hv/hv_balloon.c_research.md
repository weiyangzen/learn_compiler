# Research: sources/bpf-next/drivers/hv/hv_balloon.c

Source group: `group-001875-a2685a2a76a1`
Grouped report: `Docs/researches/groups/group-001875-a2685a2a76a1_research.md`

## `sources/bpf-next/drivers/hv/hv_balloon.c`
- Purpose: Hyper-V Dynamic Memory driver implementing protocol negotiation, balloon up/down, memory hot-add, cold-page reporting, status reporting, suspend/resume, and debugfs stats for the `HV_DM` device.
- Key symbols/config: protocol structs/enums (`dm_*`), singleton `dm_device`, work items `balloon_wrk`/`ha_wrk`, module params `hot_add` and `pressure_report_delay`, `ha_pages_in_chunk`, `post_status()`, `balloon_up()`, `balloon_down()`, `hot_add_req()`, `balloon_connect_vsp()`, page-reporting hook `hv_free_page_report()`.
- Dependencies/integration/risk/study notes: depends on VMBus packet I/O, memory hotplug APIs, memory notifiers, page reporting, and optional `CONFIG_MEMORY_HOTPLUG`/`CONFIG_DEBUG_FS`; most risk sits in the global state machine, host-driven async work, page onlining/offlining accounting, and partial hot-add coverage tracking via `hv_hotadd_state` plus gap lists.
