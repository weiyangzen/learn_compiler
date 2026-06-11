# Research: sources/bpf-next/drivers/input/touchscreen/cy8ctmg110_ts.c

Source group: `group-002033-ddc1debfa24d`
Grouped report: `Docs/researches/groups/group-002033-ddc1debfa24d_research.md`

## `sources/bpf-next/drivers/input/touchscreen/cy8ctmg110_ts.c`
- Purpose: simple I2C single-touch driver for Cypress CY8CTMG110, reading one coordinate pair and touch state from register windows.
- Important symbols: `cy8ctmg110_read_regs()`/`write_regs()` implement register IO; `cy8ctmg110_touch_pos()` reads from `CY8CTMG110_TOUCH_X1`; `cy8ctmg110_set_sleepmode()` programs wake/sleep timing registers.
- Configuration/dependencies: needs I2C, optional reset GPIO, and IRQ; coordinates are fixed to `759x465`; PM callbacks gate sleep mode and reset.
- Integration role: `probe()` allocates input device, powers through reset deassertion, exits sleep mode, installs shutdown action, and registers threaded IRQ and input device.
- Risks/study notes: `i2c_check_functionality()` asks for SMBus word support, but actual transfers use raw `i2c_transfer()`/`i2c_master_send()`; only first touch is reported although controller register map exposes second contact and gesture fields.
