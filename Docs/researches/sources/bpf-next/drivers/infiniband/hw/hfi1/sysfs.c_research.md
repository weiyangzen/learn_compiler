# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/sysfs.c

Source group: `group-001984-8e81be651dfb`
Grouped report: `Docs/researches/groups/group-001984-8e81be651dfb_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/sysfs.c`
- Purpose: sysfs exposure for HFI1 device, per-port congestion-control data, SL/SC/VL mappings, and per-SDMA-engine controls.
- Important symbols/config: binary CC readers `cc_table_bin_read()`/`cc_setting_bin_read()`; per-port groups `CCMgtA`, `sc2vl`, `sl2sc`, `vl2mtu`; device attrs like `hw_rev`, `board_id`, `tempsense`, `chip_reset`; SDMA kobjects with `cpu_list` and `vl` attributes via `hfi1_verbs_register_sysfs()`.
- Dependencies: IB sysfs helpers, RCU-protected congestion state, SDMA sysfs helpers (`sdma_get/set_cpu_to_sde_map`, `sdma_engine_get_vl`), capability checks, and device/port data structures from `hfi.h`.
- Integration role: this is the operational surface for observing driver state and steering SDMA CPU affinity from userspace; it ties directly into the SDMA mapping subsystem in `sdma.c`.
- Risks/study notes: string stores are permissive prefix checks (`"on"`, `"off"`, `"reset"`); binary CC readers trust fixed struct layouts and RCU lifetime; sysfs registration unwinds by `kobject_put()` on failure, so creation order matters when auditing teardown behavior.
