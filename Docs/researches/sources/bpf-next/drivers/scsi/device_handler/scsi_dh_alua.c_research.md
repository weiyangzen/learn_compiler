# Research: sources/bpf-next/drivers/scsi/device_handler/scsi_dh_alua.c

Source group: `group-003195-9e6c64c68e60`
Grouped report: `Docs/researches/groups/group-003195-9e6c64c68e60_research.md`

## `sources/bpf-next/drivers/scsi/device_handler/scsi_dh_alua.c`
- Purpose: generic SPC-3 ALUA device handler that discovers target port groups, tracks their access states, submits RTPG/STPG, and cooperates with multipath path activation.
- Core objects: `alua_port_group` is the shared per-TPG state/cache with kref, RCU-managed device list, delayed RTPG work, and access-state fields; `alua_dh_data` is per-device attachment state; `alua_queue_data` stores pending activation callbacks.
- Important flows: `alua_bus_attach()` allocates handler data and calls `alua_initialize()`, which checks TPGS mode and VPD 0x83, then associates the device with a shared `alua_port_group`. Runtime checks use `alua_check()` / `alua_rtpg_queue()` to schedule `alua_rtpg_work()`, which sequences `alua_tur()`, `alua_rtpg()`, and optionally `alua_stpg()`.
- Key commands: `submit_rtpg()` issues `MAINTENANCE_IN / REPORT TARGET GROUPS`; `submit_stpg()` issues `MAINTENANCE_OUT / SET TARGET GROUPS`.
- State handling: translates ALUA states into path availability in `alua_prep_fn()` and updates `sdev->access_state` for all devices in a port group when RTPG results arrive.
- Concurrency model: global `port_group_list` under `port_group_lock`; per-port-group `lock`; RCU for `dh_list` traversal and `h->pg`; workqueue `kaluad_wq` handles asynchronous failover/check activity.
- Integration role: registers a `scsi_device_handler` named `"alua"` and plugs into multipath via `.prep_fn`, `.check_sense`, `.activate`, `.rescan`, `.set_params`.
- Risks: intricate lock/RCU/refcount interplay; correctness depends on pairing `kref_get`/`kref_put`, `scsi_device_get`/`put`, and delayed-work ownership. Shared port-group state means bugs affect multiple paths simultaneously. RTPG parsing assumes device descriptors are well-formed but contains defensive retries and fallback for broken extended-header implementations.
- Study notes: start with `alua_rtpg_work()` because it is the execution hub; then read `alua_rtpg()` for protocol semantics and `alua_check_sense()` for how SCSI sense feeds state transitions.
