# Research: sources/bpf-next/drivers/hid/i2c-hid/i2c-hid-core.c

Source group: `group-001869-2fc327d68c81`
Grouped report: `Docs/researches/groups/group-001869-2fc327d68c81_research.md`

## `sources/bpf-next/drivers/hid/i2c-hid/i2c-hid-core.c`
- Purpose: core HID-over-I2C transport/PM driver. It owns descriptor fetch, HID ll_driver hooks, raw report transfer, IRQ input path, suspend/resume, and optional DRM panel-follower power sequencing.
- Important symbols: `struct i2c_hid_desc` mirrors the 30-byte HID-over-I2C descriptor; `struct i2c_hid` is the runtime state; quirk bits like `I2C_HID_QUIRK_RESET_ON_RESUME`, `...BAD_INPUT_SIZE`, `...DELAY_WAKEUP_AFTER_RESUME` steer vendor-specific behavior.
- Data path: `i2c_hid_xfer()` wraps `i2c_transfer()`, `i2c_hid_get_report()` / `i2c_hid_set_or_send_report()` build command/register payloads, `i2c_hid_get_input()` reads IRQ-driven input and forwards it via `hid_input_report()`.
- Integration role: exports `i2c_hid_core_probe/remove/shutdown` and `i2c_hid_core_pm`; OF/vendor frontends provide `struct i2chid_ops` power hooks and HID descriptor address, then reuse this core.
- Dependencies: Linux HID core, I2C, PM, IRQ, DMI override helpers from `i2c-hid.h`, and DRM panel follower APIs.
- Risks: concurrency is subtle around `cmd_lock`, `reset_lock`, IRQ enable/disable, and reset completion via `wait_event_timeout`; panel-follower path uses explicit memory barriers and asynchronous work, so ordering bugs would be hard to diagnose.
- Study notes: trace probe flow as `i2c_hid_core_probe()` -> `__i2c_hid_core_probe()` -> `hid_add_device()` -> ll_driver callbacks; the quirk table and reset/power interactions explain most device-specific branches.
