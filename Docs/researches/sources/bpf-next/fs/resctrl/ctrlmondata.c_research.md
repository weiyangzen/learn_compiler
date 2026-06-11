# Research: sources/bpf-next/fs/resctrl/ctrlmondata.c

Source group: `group-003656-d8287806d88c`
Grouped report: `Docs/researches/groups/group-003656-d8287806d88c_research.md`

## `sources/bpf-next/fs/resctrl/ctrlmondata.c`
- Purpose: implements most resctrl file I/O for control/monitor data paths: `schemata` parsing/showing, MBps event selection, monitor reads, and `io_alloc` enable/CBM management.
- Important symbols: `bw_validate()` and `cbm_validate()` enforce MBA/CAT input constraints; `parse_bw()`, `parse_cbm()`, and `parse_line()` build per-domain staged configs; `rdtgroup_schemata_write()` commits staged values through `resctrl_arch_update_domains()`; `rdtgroup_mondata_show()` formats monitor reads including fixed-point values via `print_event_value()`.
- Dependencies/config: tightly coupled to `internal.h` types (`rdtgroup`, `mon_evt`, `rmid_read`, `resctrl_schema`) and many arch hooks such as `resctrl_arch_get_config()`, `resctrl_arch_update_domains()`, `resctrl_arch_mon_ctx_alloc()`, `resctrl_arch_io_alloc_enable()`. Pseudo-lock behavior is compiled through helpers declared in `internal.h`.
- Integration role: this is the user-facing parser/formatter layer between kernfs files and hardware/resource-domain state. It stages writes, applies arch updates, and translates per-domain monitor reads into file contents.
- Risks: many operations depend on global locking plus `cpus_read_lock()`/CPU-hotplug assumptions; error handling is stringly via `rdt_last_cmd_*`; pseudo-lock and overlap rules are subtle; `io_alloc` reserves the highest CLOSID and must stay synchronized with CDP peer configs.
- Study notes: follow the write path in order: file write -> `rdtgroup_schemata_write()` -> `rdtgroup_parse_resource()` -> parser -> staged configs -> `resctrl_arch_update_domains()`. For monitoring, read `mon_event_read()` together with `monitor.c`’s `mon_event_count()`.
