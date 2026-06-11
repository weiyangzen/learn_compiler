# Research: sources/bpf-next/drivers/hwmon/pmbus/ibm-cffps.c

Source group: `group-001893-86ec5fd56f37`
Grouped report: `Docs/researches/groups/group-001893-86ec5fd56f37_research.md`

## `sources/bpf-next/drivers/hwmon/pmbus/ibm-cffps.c`
Purpose: PMBus driver for IBM Common Form Factor PSUs, with version auto-detection, debugfs diagnostics, vendor-fault translation, and LED control.

- Important symbols: `struct ibm_cffps`; debugfs readers expose input history, CCIN, firmware, max power, on/off config; `ibm_cffps_read_byte_data()`/`read_word_data()` merge `STATUS_MFR_SPECIFIC` bits into standard PMBus fault views; LED handlers drive `CFFPS_SYS_CONFIG_CMD`.
- Dependencies: PMBus core, debugfs, LED class, OF, raw I2C transfer for large history reads, locking via `pmbus_lock_interruptible()`.
- Integration role: extends PMBus hwmon with platform-facing diagnostics and front-panel LED semantics; version detection picks between two page/capability layouts.
- Risks: driver rewrites `client->name` after autodetect; debugfs and LED setup are non-fatal, so observability may vary by memory availability; vendor status mapping is partial and policy-driven.
- Study notes: one of the most feature-rich PSU drivers here; strong example of PMBus plus auxiliary management functions living in one module.
