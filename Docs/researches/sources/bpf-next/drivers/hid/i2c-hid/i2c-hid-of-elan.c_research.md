# Research: sources/bpf-next/drivers/hid/i2c-hid/i2c-hid-of-elan.c

Source group: `group-001869-2fc327d68c81`
Grouped report: `Docs/researches/groups/group-001869-2fc327d68c81_research.md`

## `sources/bpf-next/drivers/hid/i2c-hid/i2c-hid-of-elan.c`
- Purpose: OF/DT frontend for Elan/Focaltech/Ilitek/Parade HID-over-I2C touch devices with custom GPIO/regulator sequencing.
- Important symbols: `struct elan_i2c_hid_chip_data` encodes per-compatible timing, HID descriptor address, main supply name, and `power_after_backlight`; `struct i2c_hid_of_elan` holds regulators/GPIO state plus `i2chid_ops`.
- Integration role: probe acquires `reset` GPIO and supplies, loads match data, derives optional `HID_QUIRK_POWER_ON_AFTER_BACKLIGHT`, then delegates to `i2c_hid_core_probe()`.
- Dependencies: regulator, GPIO descriptor, OF match data, core `i2c_hid_core_pm` and exported core probe/remove/shutdown.
- Risks: error unwinding is tied to `no-reset-on-power-off`; the panel-follower/power-after-backlight mode assumes panel rails are already managed elsewhere for some compatibles.
- Study notes: compare the chip-data table entries to see how the same core is reused across vendors by only swapping power timings and supply topology.
