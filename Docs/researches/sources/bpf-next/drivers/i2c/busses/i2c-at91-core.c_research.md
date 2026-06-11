# Research: sources/bpf-next/drivers/i2c/busses/i2c-at91-core.c

Source group: `group-001907-2e09848ac3ff`
Grouped report: `Docs/researches/groups/group-001907-2e09848ac3ff_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-at91-core.c`
- Purpose: common AT91 TWI platform-driver glue. It provides raw MMIO helpers, interrupt save/restore, bus reset/init, SoC capability tables, probe/remove, and runtime/system PM hooks.
- Important symbols/config: `at91_twi_read/write()`, `at91_init_twi_bus()`, `at91_twi_get_driver_data()`, per-SoC `at91_twi_pdata` feature flags (`has_unre_flag`, `has_alt_cmd`, filter/hold/clear support), `platform_device_id` and `of_device_id` tables, `AUTOSUSPEND_TIMEOUT`.
- Dependencies/integration: depends on [i2c-at91.h] types/macros plus master/slave probe+init entry points; integrates clock enablement, `i2c_detect_slave_mode()`, `i2c_add_numbered_adapter()`, PM runtime, pinctrl sleep/default switching, and DT matching.
- Risks/study notes: probe behavior diverges early on `slave_detected`; suspend/resume fully reinitializes hardware with `at91_init_twi_bus()`, so register state is not preserved; `has_clear_cmd=false` on `sama5d2` is a hard-coded erratum workaround worth tracing through recovery paths.
