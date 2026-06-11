# Research: sources/bpf-next/drivers/video/fbdev/aty/radeon_pm.c

Source group: `group-003480-45b02620180c`
Grouped report: `Docs/researches/groups/group-003480-45b02620180c_research.md`

## `sources/bpf-next/drivers/video/fbdev/aty/radeon_pm.c`
- Purpose: Radeon framebuffer power-management implementation, covering dynamic clock gating, suspend-to-D2, and full reinitialization paths for selected chips/platforms.
- Important symbols/config:
  - `radeon_apply_workarounds()` matches subsystem vendor/device pairs to PM mode overrides or alternate reinit functions.
  - `radeon_pm_disable_dynamic_mode()` / `radeon_pm_enable_dynamic_mode()` program many PLL/clock force bits, with special handling for R100, RV350/M10/M11, R300-class, mobility, and IGP variants.
  - `radeon_pm_save_regs()` / `radeon_pm_restore_regs()` snapshot a large register set into `rinfo->save_regs[100]`.
  - `radeon_set_suspend()`, `radeonfb_pci_suspend_late()`, and `radeonfb_pci_resume()` integrate with fbdev blanking/engine reset and PCI PM transitions.
  - Platform-specific deep reinit flows exist for M10/M11 and M9+ (`radeon_reinitialize_M10`, `radeon_reinitialize_M9P`), mostly for PowerMac/x86 laptop edge cases.
- Dependencies/integration:
  - Used from `radeon_base.c` probe/remove and wired into `struct pci_driver.driver.pm`.
  - Relies on mode state produced by `radeon_base.c` so resume can reapply `rinfo->state`, palette, and acceleration.
- Risks:
  - `save_regs[]` is a magic-index array with no enum; maintenance risk is high.
  - Visible index collision: `save_regs[96]` is assigned `INMC(...ixR300_MC_READ_CNTL_CD)` and later overwritten with `INREG(HDP_DEBUG)`, so one saved value is lost.
  - Many sequences are hardware-script-like with undocumented “black magic” comments, fixed delays, and chipset-specific assumptions.
  - Suspend/resume correctness depends on exact ordering of clock, memory-controller, and panel operations.
- Study notes:
  - This file is best read as three layers: dynclk policy, generic suspend/resume orchestration, and rare full reinit recipes for chips that lose more state.
  - Comments explicitly acknowledge reverse-engineered behavior from firmware/X.org traces.
