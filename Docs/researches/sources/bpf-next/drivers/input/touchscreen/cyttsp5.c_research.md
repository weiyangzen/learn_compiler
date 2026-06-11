# Research: sources/bpf-next/drivers/input/touchscreen/cyttsp5.c

Source group: `group-002033-ddc1debfa24d`
Grouped report: `Docs/researches/groups/group-002033-ddc1debfa24d_research.md`

## `sources/bpf-next/drivers/input/touchscreen/cyttsp5.c`
- Purpose: full HID-over-I2C touchscreen driver for Cypress/Parade TrueTouch Gen5 devices, including bootloader exit, HID descriptor fetch, sysinfo query, multitouch, buttons, and suspend/resume power commands.
- Important symbols: `struct cyttsp5` holds command/response buffers and parsed sysinfo; `cyttsp5_read()`/`write()` wrap HID framing over regmap; `cyttsp5_startup()` sequences bootloader launch, HID descriptor fetch, touch report setup, and sysinfo load; `cyttsp5_handle_irq()` demuxes touch/button/response reports.
- Configuration/dependencies: depends on regmap, CRC-ITU-T, regulators `vdd`/`vddio`, optional reset GPIO, DT keycodes via `"linux,keycodes"`, and touchscreen property parsing; compatible `"cypress,tt21000"`.
- Integration role: common I2C probe creates regmap, then `cyttsp5_probe()` powers hardware, resets it, installs IRQ, initializes protocol state, sets up key bits, and registers an MT input device.
- Risks/study notes: touch report parsing is descriptor-independent and assumes fixed field offsets/sizes; command completion relies on IRQ-delivered responses, so interrupt loss can stall init/power transitions; button reporting calls `input_sync()` per button, which is functional but chatty.
