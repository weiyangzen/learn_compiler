# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_devlink.h

Source group: `group-002616-2da2075070a0`
Grouped report: `Docs/researches/groups/group-002616-2da2075070a0_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_devlink.h`
- Purpose: small header declaring the devlink registration and firmware reporter interfaces.
- Important symbols/configuration:
  - `qed_devlink_register()` / `qed_devlink_unregister()`.
  - `qed_fw_reporters_create()` / `qed_fw_reporters_destroy()`.
  - `qed_report_fatal_error()` as the bridge from internal error detection to devlink health.
- Dependencies:
  - `linux/qed/qed_if.h` for `struct qed_dev` and `enum qed_hw_err_type`, `net/devlink.h` for devlink types.
- Integration role:
  - Keeps devlink support loosely coupled from the rest of the driver; users only need this header to attach lifecycle and fatal-error reporting.
- Risks:
  - Minimal on its own; correctness depends entirely on the lifecycle ordering in `qed_devlink.c`.
- Study notes:
  - Treat this as the devlink-facing API surface; implementation details are all in `qed_devlink.c`.
