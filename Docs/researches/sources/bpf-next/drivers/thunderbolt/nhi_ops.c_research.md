# Research: sources/bpf-next/drivers/thunderbolt/nhi_ops.c

Source group: `group-003369-61f6cca99af7`
Grouped report: `Docs/researches/groups/group-003369-61f6cca99af7_research.md`

## `sources/bpf-next/drivers/thunderbolt/nhi_ops.c`
- Purpose: Ice Lake and later NHI-specific power-management/force-power operations layered under the generic NHI driver.
- Important symbols/config:
  - `icl_nhi_force_power()` toggles VSEC force-power bits and waits for firmware readiness.
  - LC mailbox helpers: `icl_nhi_lc_mailbox_cmd()`, `icl_nhi_lc_mailbox_cmd_complete()`.
  - `icl_nhi_set_ltr()` programs LTR from VSEC max values.
  - Suspend/resume logic:
    - `icl_nhi_suspend()` powers down only when no downstream device is connected; for ICM cases it also issues `ICL_LC_PREPARE_FOR_RESET`.
    - `icl_nhi_suspend_noirq()` uses firmware-assisted `GO2SX` mailbox commands when suspending via firmware.
    - `icl_nhi_resume()` force-powers the controller and restores LTR.
  - `icl_nhi_ops` exports the hook table used by selected PCI IDs in `nhi.c`.
- Dependencies: PCI config VSEC register definitions from `nhi_regs.h`, suspend-state helpers, root switch/device topology from core Thunderbolt objects.
- Integration role: specialization layer for controllers where the host controller remains enumerated but firmware/runtime power must be explicitly managed.
- Risks:
  - Suspend behavior depends on `tb_switch_is_icm(tb->root_switch)` and child-device presence; wrong topology state could mis-handle power sequencing.
  - Firmware readiness polling uses fixed retry windows; slow firmware appears as `-ETIMEDOUT`.
- Study notes: pair with `nhi.c` PM callbacks and `nhi_regs.h` VSEC definitions.
