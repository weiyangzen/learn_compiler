# Research: sources/bpf-next/drivers/scsi/qedf/qedf_attr.c

Source group: `group-003254-e99a7d51699b`
Grouped report: `Docs/researches/groups/group-003254-e99a7d51699b_research.md`

## `sources/bpf-next/drivers/scsi/qedf/qedf_attr.c`
Implements host sysfs attributes and per-host binary sysfs exposure for GRC dump capture/readout. It also handles vport-to-base-port indirection where attributes must operate on the physical/base adapter.

- Important symbols: `qedf_is_vport()`, `qedf_get_base_qedf()`, read-only attributes `fcoe_mac` and `fka_period`, `qedf_capture_grc_dump()`, and binary sysfs handlers for `grcdump`.
- Dependencies: uses libfc/libfcoe host objects (`fc_lport`, `vport_to_shost`, `fc_fcoe_set_mac`), debug helpers from `qedf_dbg.*`, and QED common ops through `qed_ops`.
- Integration role: exposes driver/firmware state to userspace and emits a uevent after successful GRC capture via `qedf_uevent_emit()`. `qedf_create_sysfs_ctx_attr()` and `qedf_remove_sysfs_ctx_attr()` are the attach/detach hooks used elsewhere.
- Risks: `qedf_sysfs_write_grcdump()` writes `buf[1] = 0` directly into the sysfs write buffer and only handles single-character commands safely; that is a fragile parsing pattern. Clearing a dump does `memset(qedf->grcdump, 0, qedf->grcdump_size)` without checking `grcdump` non-NULL.
- Study notes: the vport path matters because only the base PF should own the actual GRC dump buffer/capture flag.
