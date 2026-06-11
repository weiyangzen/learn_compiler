# Research: sources/bpf-next/drivers/input/joystick/adafruit-seesaw.c

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/joystick/adafruit-seesaw.c`
- Purpose: I2C joystick/gamepad driver for the Adafruit Mini I2C Gamepad using Seesaw firmware.
- Important symbols: register constants, `struct seesaw_gamepad`, `seesaw_register_read/write_*()`, `seesaw_read_data()`, polling callback `seesaw_poll()`, sparse keymap `seesaw_buttons_new`, `seesaw_probe()`.
- Dependencies: I2C core, input polling helper, sparse keymap library, devm-managed input device allocation.
- Integration role: resets/configures the Seesaw device, sets GPIO pull-ups for buttons, reports two analog axes plus six buttons through a polled input device.
- Risks/study notes: no interrupt support yet; button state is active-low and masked explicitly; register I/O assumes successful full-length transfers and does not validate short positive transfer counts; polling interval bounds are exposed through input poller sysfs.
