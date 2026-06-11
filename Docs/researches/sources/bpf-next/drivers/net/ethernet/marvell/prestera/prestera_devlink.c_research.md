# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_devlink.c

Source group: `group-002543-3a4bcb7703a1`
Grouped report: `Docs/researches/groups/group-002543-3a4bcb7703a1_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_devlink.c`
- Purpose: wires the Prestera switch into Linux `devlink` for device info, per-port registration, packet trap registration/reporting, and trap drop counters.
- Important symbols/config: `prestera_trap_groups_arr` defines generic trap groups with no policers; `prestera_trap_items_arr` is the driver’s trap table mapping devlink trap descriptors to firmware CPU codes; `prestera_dl_ops` exposes `.info_get`, trap init/action/counter callbacks. Trap metadata is fixed to `DEVLINK_TRAP_METADATA_TYPE_F_IN_PORT`.
- Dependencies: uses `devlink` core APIs plus `prestera_hw_cpu_code_counters_get()` for drop counters and `struct prestera_switch/port/device` from Prestera core headers.
- Integration role: `prestera_main.c` allocates devlink storage through `prestera_devlink_alloc()`, registers traps during switch init, registers each front-panel port with devlink, and later calls `prestera_devlink_trap_report()` when RX code paths decode a CPU code.
- Risks: trap action changes are rejected unconditionally (`-EOPNOTSUPP`), so devlink control is mostly introspective; trap lookup is linear by CPU code and trap ID; CPU code/trap table consistency is manual and easy to drift; `trap_data` lifetime assumes register/unregister symmetry.
- Study notes: driver-specific trap IDs start at `DEVLINK_TRAP_GENERIC_ID_MAX`; generic and driver-specific traps are mixed in one static array, so understanding CPU-code semantics requires tracking both devlink macros and hardware code assignments.
