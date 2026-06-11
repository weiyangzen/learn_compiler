# Research: sources/bpf-next/drivers/hwmon/pmbus/pli1209bc.c

Source group: `group-001895-546a1a2f191c`
Grouped report: `Docs/researches/groups/group-001895-546a1a2f191c_research.md`

## `sources/bpf-next/drivers/hwmon/pmbus/pli1209bc.c`
- Purpose: PMBus driver for Vicor `PLI1209BC` digital supervisor with two pages but only page 1 exposed as meaningful telemetry/regulator output.
- Important symbols/config: Static platform data disables capability probing (`PMBUS_NO_CAPABILITY`); `pli1209bc_read_word_data()` rescales `READ_POUT` and returns zero for invalid off-state VOUT/TEMP reads; optional regulator exposes only `vout2`.
- Dependencies/integration: Probe only sets `client->dev.platform_data` then calls `pmbus_do_probe()`. Core conversion handles the rest via direct coefficients and page layout.
- Risks/study notes: Page 0 is intentionally omitted from `func[]` because it is aggregate/redundant. Returning zero instead of an error for off-state invalid readings is a policy choice that may hide device/offline distinction.
