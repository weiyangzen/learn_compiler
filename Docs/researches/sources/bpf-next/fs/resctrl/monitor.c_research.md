# Research: sources/bpf-next/fs/resctrl/monitor.c

Source group: `group-003656-d8287806d88c`
Grouped report: `Docs/researches/groups/group-003656-d8287806d88c_research.md`

## `sources/bpf-next/fs/resctrl/monitor.c`
- Purpose: manages monitoring state and RMID lifecycle, including limbo/free tracking, MBM counter assignment, overflow polling, and monitor-event registration/configuration.
- Important symbols: `struct rmid_entry` plus `rmid_free_lru`, `rmid_ptrs`, and `closid_num_dirty_rmid` implement reusable RMID accounting; `alloc_rmid()`/`free_rmid()` drive group monitor-ID allocation; `mon_event_count()` and its helpers perform event reads; `mbm_handle_overflow()` updates MBM state and MBA software control feedback.
- Dependencies/config: relies on arch RMID encoding/decoding and reads (`resctrl_arch_rmid_idx_*`, `resctrl_arch_rmid_read`, `resctrl_arch_cntr_read`, `resctrl_arch_config_cntr`, etc.). `CONFIG_RESCTRL_RMID_DEPENDS_ON_CLOSID` changes allocation strategy significantly.
- Integration role: this is the runtime monitoring engine behind files created by `rdtgroup.c` and read through `ctrlmondata.c`. It also initializes event visibility and BMEC/assignment-related features for L3 monitor resources.
- Risks: RMID reuse is correctness-sensitive; limbo cleanup depends on periodic occupancy reads and force-free fallback during offline; partial counter assignment is explicitly possible; overflow work iterates all groups under the global mutex and may become expensive.
- Study notes: separate the subsystem into three concerns: RMID allocator, event read path, and MBM-assignable-counter management. `mon_event_all[]` is the authoritative event table.
