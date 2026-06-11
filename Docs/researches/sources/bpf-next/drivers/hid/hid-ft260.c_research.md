# Research: sources/bpf-next/drivers/hid/hid-ft260.c

Source group: `group-001859-39c4a38d3978`
Grouped report: `Docs/researches/groups/group-001859-39c4a38d3978_research.md`

## `sources/bpf-next/drivers/hid/hid-ft260.c`
Purpose: HID transport driver for FTDI FT260 USB HID-to-I2C bridge, exposing an `i2c_adapter` plus sysfs controls for bridge state and clocking.

- Important symbols/config: `FT260_RD_DATA_MAX`/`FT260_WR_DATA_MAX` cap transfer chunking; `FT260_WAKEUP_NEEDED_AFTER_MS` drives periodic wake/status reads; packed report structs mirror device feature/output/input report ABI; `struct ft260_device` holds HID handle, I2C adapter, completion, buffers, and cached clock.
- Dependencies: HID core (`hid_hw_raw_request`, `hid_hw_output_report`, power hints), I2C core (`i2c_adapter`, SMBus ops), USB interface inspection, sysfs attributes.
- Integration role: `ft260_probe()` verifies USB/HID access, checks interface mode, initializes adapter quirks/algo, and registers sysfs group. `ft260_raw_event()` assembles incoming read reports into `read_buf` and completes blocked readers. `ft260_i2c_xfer()`/`ft260_smbus_xfer()` serialize all transfers behind `dev->lock`.
- Risks: multi-part read path depends on correct report sizing and completion timing; many error paths collapse to `-EIO`, hiding device-specific status; sysfs store macros accept raw values with little semantic validation; combined-write-read is intentionally limited to first message length `<= 2`.
- Study notes: this is a good example of HID used as a transport for another bus. Read `ft260_xfer_status()`, `ft260_hid_output_report_check_status()`, and `ft260_i2c_read()` together to understand wakeup, polling, and async input-report completion.
