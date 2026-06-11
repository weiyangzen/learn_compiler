# Research: sources/bpf-next/drivers/hid/i2c-hid/i2c-hid-of.c

Source group: `group-001869-2fc327d68c81`
Grouped report: `Docs/researches/groups/group-001869-2fc327d68c81_research.md`

## `sources/bpf-next/drivers/hid/i2c-hid/i2c-hid-of.c`
- Purpose: generic Open Firmware / device-property HID-over-I2C frontend.
- Important symbols: `struct i2c_hid_of` stores client, optional reset GPIO, bulk supplies `vdd`/`vddl`, and post-power/reset delays; `hid-descr-addr` is mandatory.
- Integration role: parses generic properties, optional inversion booleans into HID quirks, then forwards to `i2c_hid_core_probe()`.
- Dependencies: device properties, GPIO, bulk regulators, OF/i2c device tables.
- Risks: comment explicitly says `post-reset-deassert-delay-ms` is kernel-internal and not a DT binding; using it in DT would be ABI creep. Generic supply names may not fit all hardware without board glue.
- Study notes: this is the minimum adapter layer for platforms that do not need a vendor-specific frontend.
