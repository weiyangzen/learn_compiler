# Research: sources/bpf-next/drivers/video/fbdev/aty/radeonfb.h

Source group: `group-003480-45b02620180c`
Grouped report: `Docs/researches/groups/group-003480-45b02620180c_research.md`

## `sources/bpf-next/drivers/video/fbdev/aty/radeonfb.h`
- Purpose: shared internal header for the Radeon fbdev driver family. It defines chipset families/flags, runtime state structs, register access macros, helper inlines, and cross-file function declarations.
- Important symbols/config:
  - Family/flag enums: `enum radeon_family`, `enum radeon_chip_flags`, `enum radeon_errata`, `enum radeon_montype`, `enum ddc_type`, `enum radeon_pm_mode`.
  - Core state carriers: `struct pll_info`, `struct radeon_regs`, `struct panel_info`, `struct radeon_i2c_chan`, `struct radeonfb_info`.
  - IO/PLL macros: `INREG*`, `OUTREG*`, `INPLL`, `OUTPLL`, `OUTPLLP`, BIOS accessors, and convenience wrappers `radeon_engine_idle()`, `radeon_fifo_wait()`, `radeon_msleep()`.
  - Small but important helpers: `round_div()`, `var_to_depth()`, `radeon_get_dstbpp()`.
- Dependencies/integration:
  - All Radeon fbdev source files in this subset include it.
  - It pulls in `<video/radeon.h>` for register definitions and conditionally exposes I2C/backlight/PM pieces via config macros.
- Risks:
  - Many macros assume a local variable named `rinfo` exists; that implicit contract increases coupling and reduces local readability.
  - `struct radeon_regs` is much larger than what each writer/restorer actually populates, so partial state use is easy to miss.
- Study notes:
  - This header is the best map of driver vocabulary: chip taxonomy, monitor taxonomy, the per-device state object, and cross-file APIs all live here.
  - `PRIMARY_MONITOR(rinfo)` currently aliases `mon1_type`; multi-head support remains asymmetrical.
