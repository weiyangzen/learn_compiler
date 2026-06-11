# Research: sources/bpf-next/drivers/video/fbdev/aty/radeon_base.c

Source group: `group-003480-45b02620180c`
Grouped report: `Docs/researches/groups/group-003480-45b02620180c_research.md`

## `sources/bpf-next/drivers/video/fbdev/aty/radeon_base.c`
- Purpose: main `radeonfb` PCI framebuffer driver body. It enumerates supported Radeon PCI IDs, maps MMIO/VRAM/ROM, probes clocks/VRAM/monitors, installs `fb_ops`, performs mode setting, palette updates, blanking, and driver/module lifecycle.
- Important symbols/config:
  - `radeonfb_pci_table` binds many ATI PCI IDs to `CHIP_FAMILY_*` plus flags like `CHIP_HAS_CRTC2`, `CHIP_IS_MOBILITY`, `CHIP_IS_IGP`.
  - Global module params/boot options drive behavior: `noaccel`, `default_dynclk`, `nomodeset`, `mirror`, `force_dfp`, `ignore_edid`, `monitor_layout`, `force_measure_pll`, `nomtrr`, `panel_yres`, `mode_option`, and x86 PM knobs `force_sleep`/`ignore_devlist`.
  - Core register helpers are `_OUTREGP`, `__INPLL`, `__OUTPLL`, `__OUTPLLP`, FIFO/engine wait helpers, ROM mapping helpers, PLL probing, and mode writers like `radeon_write_mode()` / `radeonfb_set_par()`.
  - `radeonfb_ops` wires fbdev entry points to local mode/palette/blank/ioctl paths and to acceleration helpers declared in the header.
- Dependencies/integration:
  - Depends heavily on `radeonfb.h` IO macros/state structs and on register definitions from `<video/radeon.h>`.
  - Calls into `radeon_monitor.c` for screen probing and mode DB creation, `radeon_i2c.c` for DDC buses, and `radeon_pm.c` for dynamic clocks/suspend support.
  - Exposes EDID through sysfs binary attributes `edid1`/`edid2`.
- Risks:
  - BIOS/ROM parsing is pointer-offset heavy and trusts ROM contents after minimal signature checks.
  - Many hardware waits are long polling loops with fixed timeout/error printk only.
  - `radeonfb_check_var()` assigns `v.transp.offset` and `v.transp.length` to `0` in the final chained assignment, which visibly overwrites the earlier 32bpp alpha setup.
  - Large amounts of behavior are chipset/arch conditional, making control flow hard to reason about and easy to regress.
- Study notes:
  - The probe path is the integration spine: PCI enable -> map MMIO/VRAM/ROM -> detect VRAM/PLL -> init I2C -> detect monitors/modes -> save state -> init PM -> register fbdev.
  - Mode programming is split into timing construction (`radeonfb_set_par`), PLL construction (`radeon_calc_pll_regs`), and register emission (`radeon_write_mode`).
  - LVDS handling is stateful and timer-driven; delayed power sequencing is part of normal blank/unblank logic.
