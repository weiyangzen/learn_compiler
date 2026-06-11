# Research: sources/bpf-next/drivers/iio/light/ltrf216a.c

Source group: `group-001954-3bc9926eb684`
Grouped report: `Docs/researches/groups/group-001954-3bc9926eb684_research.md`

## `sources/bpf-next/drivers/iio/light/ltrf216a.c`
- Purpose: ALS-only driver for LTRF216A and compatible LTR308 parts, exposing raw counts, processed lux, writable integration time, and runtime-PM-backed one-shot reads.
- Important symbols/config: `ltr_chip_info` differentiates chips with/without clear-data registers and per-chip lux multipliers; `ltrf216a_read_data()` polls `LTRF216A_MAIN_STATUS` for `LTRF216A_ALS_DATA_STATUS` then reads 24-bit data; processed lux is reported as a fractional value over `als_gain_fac * int_time_fac`.
- Dependencies/integration: built on `regmap` with custom readable/writable/volatile callbacks, runtime PM with regcache save/restore, and match-data-provided chip info from OF/I2C IDs.
- Risks/study notes: `ltrf216a_get_lux()` takes a runtime-PM reference and returns early on read failure without a matching `pm_runtime_put_autosuspend()`, so failed processed reads can leak a PM usage count; gain is hardcoded (`als_gain_fac = 3`) even though an `ALS_GAIN` register exists; regmap locking is disabled and external mutexing is expected.
