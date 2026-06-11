# Research: sources/bpf-next/drivers/media/i2c/rj54n1cb0c.c

Source group: `group-002149-7550e2e488d0`
Grouped report: `Docs/researches/groups/group-002149-7550e2e488d0_research.md`

## `sources/bpf-next/drivers/media/i2c/rj54n1cb0c.c`
- Purpose: V4L2 I2C subdevice driver for the Sharp `RJ54N1CB0C` CMOS sensor, handling power, register init, format negotiation, crop/scale, and a small control set.
- Important symbols/config:
  - Large banked register map (`RJ54N1_*`), banked through register `0xff`; `reg_read()`/`reg_write()` cache `rj54n1->bank`.
  - Static init tables `bank_4`, `bank_5`, `bank_7`, `bank_8`, `bank_10` encode vendor setup sequences.
  - `struct rj54n1` stores V4L2 subdev/control state, active format, crop rectangle, resize ratio, GPIOs, and derived `tgclk_mhz`.
  - `rj54n1_sensor_scale()` is the core geometry path: programs output size, resize factor, skip mask, WB window, antiflicker tuning, and resize trigger.
- Dependencies/integration:
  - Linux I2C SMBus byte ops, clocks, GPIO descriptors, V4L2 subdev/pad/control APIs.
  - Uses platform data (`struct rj54n1_pdata` from `media/i2c/rj54n1cb0c.h`) rather than DT/ACPI.
  - Registers as a single async V4L2 subdevice.
- Risks:
  - Heavy reliance on undocumented magic register tables and fixed sleeps (`230ms`, `700ms`).
  - Power/init is partly lazy in `set_fmt()` by probing `RJ54N1_RESET_STANDBY`, not via modern runtime PM.
  - Crop location is not programmable; comments note auto-centering only.
  - Old-style resource lifetime (`clk_get`, manual `gpiod_put`) is more error-prone than devm-managed patterns.
- Study notes:
  - Read `rj54n1_reg_init()` then `rj54n1_set_fmt()`/`rj54n1_sensor_scale()` together; that is the operational path.
  - The resize math and skip-mask programming are the most hardware-specific parts.
