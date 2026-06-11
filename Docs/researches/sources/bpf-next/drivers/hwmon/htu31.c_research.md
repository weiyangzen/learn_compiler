# Research: sources/bpf-next/drivers/hwmon/htu31.c

Source group: `group-001884-b9e28aaead2b`
Grouped report: `Docs/researches/groups/group-001884-b9e28aaead2b_research.md`

## `sources/bpf-next/drivers/hwmon/htu31.c`
Purpose: hwmon driver for Measurement Specialties HTU31 temperature/humidity sensors, with CRC validation, heater control, and serial-number debugfs exposure.

Important symbols/configuration: `struct htu31_data` holds the client, mutex, conversion wait time, cached readings, 3-byte serial number, and heater state; `htu31_data_fetch_command()` issues a conversion command, waits, performs a two-message read transaction, and verifies separate CRCs for temperature and humidity; `heater_enable` is a writable sysfs attribute; `serial_number` is exposed via debugfs.

Dependencies/integration: uses `crc8` tables initialized at probe, I2C message transfers, `devm_hwmon_device_register_with_info()`, and `client->debugfs` for the extra debugfs file. The hwmon side exposes only `temp1_input` and `humidity1_input`; heater control is outside standard hwmon attrs via an extra attribute group.

Risks: `heater_enable_store()` checks only `ret < 0`, so a short positive write from `i2c_master_send()` would still be treated as success. Read path performs a fresh conversion every time and logs CRC failures as hard I/O errors. Debugfs setup assumes the I2C core/client has a usable `debugfs` parent.

Study notes: this is a modern sensor driver with better integrity checking than `hs3001`/`hih6130`. The split between standard hwmon channels and driver-specific control/debug surfaces is clear.
