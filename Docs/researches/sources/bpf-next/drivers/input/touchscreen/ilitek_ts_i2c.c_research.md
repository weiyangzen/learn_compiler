# Research: sources/bpf-next/drivers/input/touchscreen/ilitek_ts_i2c.c

Source group: `group-002034-274bede7e9f1`
Grouped report: `Docs/researches/groups/group-002034-274bede7e9f1_research.md`

## `sources/bpf-next/drivers/input/touchscreen/ilitek_ts_i2c.c`
- Purpose: ILITEK driver for 23xx/25xx/Lego-series controllers using a protocol-command table instead of per-register ad hoc logic.
- Important symbols: `ilitek_protocol_map` command table, `ilitek_i2c_write_and_read()`, protocol init/version reads, `ilitek_process_and_report_v6()` multi-packet report parser, and sysfs for firmware version/product ID.
- Dependencies/integration: optional reset GPIO, I2C/ACPI/OF binding, input MT setup based on firmware-reported screen and TP resolution, and PM sleep/wake commands.
- Risks/study notes: parser assumes report ID `0x48` and 64-byte packet chunks; unsupported/old protocol versions are explicitly rejected; suspend may either sleep IC or just rely on wakeup capability policy.
