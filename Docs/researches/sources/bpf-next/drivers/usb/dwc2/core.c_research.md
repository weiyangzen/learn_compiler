# Research: sources/bpf-next/drivers/usb/dwc2/core.c

Source group: `group-003406-a66a9fd6335f`
Grouped report: `Docs/researches/groups/group-003406-a66a9fd6335f_research.md`

## `sources/bpf-next/drivers/usb/dwc2/core.c`
Purpose: common hardware-management layer for DWC2, shared by host and gadget sides. It handles register backup/restore, power-state transitions, core reset, PHY selection/init, mode forcing, FIFO flushing, and capability queries.

Important symbols/configuration:
- Suspend/restore state: `dwc2_backup_global_registers()`, `dwc2_restore_global_registers()`, `dwc2_restore_essential_regs()`, `dwc2_hib_restore_common()`.
- Power-state transitions delegate by current/backup mode:
  - `dwc2_enter_partial_power_down()`
  - `dwc2_exit_partial_power_down()`
  - `dwc2_enter_hibernation()`
  - `dwc2_exit_hibernation()`
- Mode control: `dwc2_force_mode()`, `dwc2_force_dr_mode()`, internal `dwc2_clear_force_mode()`, `dwc2_wait_for_mode()`, `dwc2_iddig_filter_enabled()`.
- Reset path: `dwc2_core_reset()` handles revision-specific reset completion semantics and clears gadget FIFO map to avoid stale state across mode changes.
- PHY init: `dwc2_phy_init()` dispatches to `dwc2_fs_phy_init()` or `dwc2_hs_phy_init()`, then programs ULPI/turnaround/overcurrent-related bits.
- Register dumps are gated by `#ifdef DEBUG`.

Dependencies/integration:
- Heavily depends on register definitions/macros and struct layout from `core.h`/`hw.h`.
- Delegates host/gadget-specific power flows to functions declared in `core.h` and implemented elsewhere.
- Uses runtime params (`hsotg->params`) and autodetected hardware caps (`hsotg->hw_params`) together; this is where policy meets silicon capability.

Risks:
- Many routines manipulate silicon state with strict ordering and microsecond delays; these are timing-sensitive and hardware-revision-sensitive.
- `dwc2_core_reset()` has multiple behavioral branches keyed on SNPS revision and OTG debounce state; regressions here can brick mode switching.
- The code assumes that register backup validity flags are maintained correctly; bad sequencing yields partial restores.
- Comments note known warning scenarios around host/device switches and FIFO map persistence.

Study notes:
- Read `dwc2_core_reset()` and `dwc2_phy_init()` first; they explain most bring-up complexity.
- The interplay between `hw_params` and `params` is central: hardware says what exists, params say what the driver will actually use.
- `dwc2_hw_is_otg/host/device()` are simple but foundational for understanding downstream conditionals.
