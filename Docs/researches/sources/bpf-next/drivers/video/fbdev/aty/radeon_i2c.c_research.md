# Research: sources/bpf-next/drivers/video/fbdev/aty/radeon_i2c.c

Source group: `group-003480-45b02620180c`
Grouped report: `Docs/researches/groups/group-003480-45b02620180c_research.md`

## `sources/bpf-next/drivers/video/fbdev/aty/radeon_i2c.c`
- Purpose: bit-banged I2C/DDC support for Radeon GPIO pins, mainly to read EDID and classify attached displays.
- Important symbols/config:
  - GPIO callbacks `radeon_gpio_setscl/setsda/getscl/getsda` manipulate `chan->ddc_reg` using Radeon DDC bit definitions.
  - `radeon_setup_i2c_bus()` fills `struct i2c_adapter` and `struct i2c_algo_bit_data`, sets `udelay=10`, `timeout=20`, raises lines, then registers the bus with `i2c_bit_add_bus()`.
  - `radeon_create_i2c_busses()` instantiates four buses: `monid`, `dvi`, `vga`, `crt2`.
  - `radeon_probe_i2c_connector()` reads EDID via `fb_ddc_read()` and maps it to `MT_LCD`/`MT_DFP`/`MT_CRT`.
- Dependencies/integration:
  - Controlled by `CONFIG_FB_RADEON_I2C`.
  - Consumed by monitor detection in `radeon_monitor.c`; buses are created/deleted from the PCI probe/remove path in `radeon_base.c`.
- Risks:
  - `radeon_probe_i2c_connector()` indexes `rinfo->i2c[conn - 1]`; callers must only pass valid 1..4 connector IDs.
  - EDID classification is intentionally simple: bit `0x14 & 0x80` drives digital vs CRT, with a mobility/LVDS special case.
- Study notes:
  - This file is small but critical: it is the bridge from raw GPIO registers to fbdev EDID parsing.
  - It does not own connector policy; it only exposes buses and a minimal connector-type heuristic.
