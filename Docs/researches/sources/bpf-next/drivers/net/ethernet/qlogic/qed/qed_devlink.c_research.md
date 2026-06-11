# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_devlink.c

Source group: `group-002616-2da2075070a0`
Grouped report: `Docs/researches/groups/group-002616-2da2075070a0_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_devlink.c`
- Purpose: devlink integration for the `qed` driver, including firmware fatal health reporting, dump/recovery hooks, runtime parameter registration, and firmware/board version exposure.
- Important symbols/configuration:
  - `enum qed_devlink_param_id` defines a driver-specific runtime bool param `iwarp_cmt`.
  - Health reporter path: `qed_report_fatal_error()`, `qed_fw_fatal_reporter_dump()`, `qed_fw_fatal_reporter_recover()`, `qed_fw_reporters_create/destroy()`.
  - Info exposure: `qed_devlink_info_get()` publishes board serial number plus stored MFW version and running app FW version.
  - Registration: `qed_devlink_register()` allocates devlink, registers params, creates reporter, then registers device; unregister path tears down in reverse.
- Dependencies:
  - Linux devlink core, `qed_dbg_all_data_size()` / `qed_dbg_all_data()` for binary dump capture, `qed_recovery_process()` for health recovery, and `common_dev_info`/`hw_info.part_num` fields populated elsewhere.
- Integration role:
  - Bridges driver-internal fatal error handling into standard kernel management interfaces.
  - Exposes a control plane knob (`cdev->iwarp_cmt`) and operational metadata without touching data path logic.
- Risks:
  - Debug dump allocates a monolithic `vzalloc()` buffer sized by firmware debug helpers; large dumps can fail under memory pressure.
  - `qed_dl_param_get/set()` ignore `id` because only one param exists; safe now but brittle if more params are added without dispatching.
  - Recovery is unconditional through `qed_recovery_process()`, so caller expectations depend on that global recovery machinery.
- Study notes:
  - Follow fatal-error flow from a hardware/firmware detection site into `qed_report_fatal_error()`, then into reporter dump/recover callbacks.
