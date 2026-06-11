# Research: sources/bpf-next/drivers/resctrl/mpam_resctrl.c

Source group: `group-003138-880ae9e01c4a`
Grouped report: `Docs/researches/groups/group-003138-880ae9e01c4a_research.md`

## `sources/bpf-next/drivers/resctrl/mpam_resctrl.c`
- Purpose: adapts MPAM classes/components into the generic Linux resctrl filesystem model, despite resctrl’s Intel-shaped assumptions.
- Important symbols: `mpam_resctrl_controls[]` maps MPAM classes to resctrl resources (`L2`, `L3`, `MBA`); `mpam_resctrl_counters[]` maps MPAM monitor-capable classes to resctrl events. Core flows are `mpam_resctrl_setup()`, `mpam_resctrl_control_init()`, `mpam_resctrl_monitor_init()`, `mpam_resctrl_online_cpu()/offline_cpu()`, `resctrl_arch_update_one()`, and CDP emulation helpers.
- Dependencies/config: depends on cacheinfo topology, resctrl core APIs, MPAM task/CPU register helpers from `asm/mpam.h`, and the class/component topology built by `mpam_devices.c`.
- Integration role: selects which MPAM classes are safe to expose as cache partitioning, MBA, and occupancy counters; builds synthetic resctrl domains; translates closid/rmid into MPAM PARTID/PMG; and emulates CDP by assigning separate I/D PARTIDs.
- Risks/study notes: the file repeatedly works around resctrl’s assumption that monitoring lives on L3. Topology validation (`topology_matches_l3()`, `traffic_matches_l3()`) is central to deciding whether non-L3 MPAM resources can be exposed safely. CDP emulation is explicitly warned as risky/expert-only because it globally changes task/CPU MPAM defaults and can consume PARTID space aggressively.
