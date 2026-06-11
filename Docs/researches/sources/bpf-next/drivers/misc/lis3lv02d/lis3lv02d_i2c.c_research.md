# Research: sources/bpf-next/drivers/misc/lis3lv02d/lis3lv02d_i2c.c

Source group: `group-002305-c381ad6b654a`
Grouped report: `Docs/researches/groups/group-002305-c381ad6b654a_research.md`

## `sources/bpf-next/drivers/misc/lis3lv02d/lis3lv02d_i2c.c`
- Purpose: I2C transport layer for the LIS3LV02D core, adding regulator control, optional block reads, OF parsing, and PM hooks.
- Important symbols:
  - Regulator helper `lis3_reg_ctrl()`.
  - Bus ops: `lis3_i2c_read()`, `lis3_i2c_write()`, `lis3_i2c_blockread()`, `lis3_i2c_init()`.
  - Probe/remove and PM: `lis3lv02d_i2c_probe()`, `lis3lv02d_i2c_remove()`, runtime/system suspend helpers.
- Dependencies/integration:
  - Populates the global `lis3_dev` core object and then calls `lis3lv02d_init_device()`.
  - Uses optional DT bindings and platform data to configure axis mapping, interrupts, and block-read support.
- Risks:
  - Shares the global `lis3_dev`; multiple I2C devices are not cleanly modeled.
  - `lis3_i2c_read()` ignores SMBus error returns and always returns `0` after assigning the byte, which can hide bus faults.
  - Probe powers the device on twice conceptually: explicit regulator enable plus core init path.
- Study notes:
  - This is a relatively thin glue file; the important behavior is what it wires into `lis3_dev`.
  - Runtime PM simply maps to core `poweron/poweroff`.
