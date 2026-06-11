# Research: sources/bpf-next/drivers/i2c/busses/i2c-qcom-cci.c

Source group: `group-001913-655e0b181407`
Grouped report: `Docs/researches/groups/group-001913-655e0b181407_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-qcom-cci.c`
- Purpose: Qualcomm Camera Control Interface driver that exposes one or two I2C adapters backed by CCI command queues, primarily for camera/sensor buses.
- Important symbols/config: `struct cci_data` supplies per-hardware timing tables, queue depths, and adapter quirks; transfers are queue-based via `cci_i2c_write()`/`cci_i2c_read()` using `CCI_I2C_SET_PARAM`, `WRITE`, `READ`, and `REPORT` words; `cci_isr()` decodes queue/report/reset/error interrupts and may halt/reset masters on failure.
- Dependencies/integration/risks: depends on DT child nodes with `reg` selecting master index and optional `clock-frequency` mapping to standard/fast/fast-plus timing tables, plus bulk clocks and runtime PM; max transfer sizes are enforced through adapter quirks and queue depth, and read-path unpacking intentionally skips the first byte of the first read word, so queue format assumptions and error-recovery reset flow are the main study points.
