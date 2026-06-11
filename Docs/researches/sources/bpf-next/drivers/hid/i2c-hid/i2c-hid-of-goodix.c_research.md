# Research: sources/bpf-next/drivers/hid/i2c-hid/i2c-hid-of-goodix.c

Source group: `group-001869-2fc327d68c81`
Grouped report: `Docs/researches/groups/group-001869-2fc327d68c81_research.md`

## `sources/bpf-next/drivers/hid/i2c-hid/i2c-hid-of-goodix.c`
- Purpose: OF/DT frontend for Goodix HID-over-I2C touchscreens with simpler timing data than the Elan variant.
- Important symbols: `struct goodix_i2c_hid_timing_data`; `no_reset_during_suspend` DT property changes whether reset is asserted during power-down.
- Integration role: probe wires `power_up`/`power_down` hooks, grabs `vdd`, `mainboard-vddio`, and reset GPIO, then calls `i2c_hid_core_probe(client, ..., 0x0001, 0)`.
- Dependencies: regulator/GPIO/OF infrastructure and the generic core PM ops.
- Risks: if `no-reset-during-suspend` is wrong for the board, resume behavior changes materially; supply name `mainboard-vddio` is board-specific and must match DT exactly.
- Study notes: the main distinction from `i2c-hid-of-elan.c` is that vendor quirks mostly live in the core quirk table, while this file focuses on power rail timing.
