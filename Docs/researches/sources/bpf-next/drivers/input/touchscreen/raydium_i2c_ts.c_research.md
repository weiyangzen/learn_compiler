# Research: sources/bpf-next/drivers/input/touchscreen/raydium_i2c_ts.c

Source group: `group-002036-39df35ddf501`
Grouped report: `Docs/researches/groups/group-002036-39df35ddf501_research.md`

## `sources/bpf-next/drivers/input/touchscreen/raydium_i2c_ts.c`
- Purpose: full-featured I2C touchscreen driver with normal reporting, bootloader detection, in-field firmware update, calibration, and suspend/resume support.
- Key symbols/config: `raydium_i2c_send/read()` enforce page-switch + transfer atomicity; `struct raydium_info`/`struct raydium_data_info` define controller metadata; `raydium_i2c_fw_update()` loads `raydium_%#04x.fw`; sysfs attributes expose versions, boot mode, update, calibration.
- Dependencies/integration: uses raw I2C (not regmap by design), regulators `avdd`/`vccio`, optional reset GPIO, threaded IRQ, firmware loader, ACPI/OF IDs, PM sleep ops, multitouch input slots.
- Risks/study notes: driver is highly protocol-specific and bootloader-heavy, so firmware ABI drift is the main risk; IRQ is disabled during update, and boot mode recovery paths matter; CRC/checksum handling is custom and worth tracing alongside packet layout and firmware file format.
