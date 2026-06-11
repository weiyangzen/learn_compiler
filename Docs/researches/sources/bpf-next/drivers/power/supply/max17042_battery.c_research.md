# Research: sources/bpf-next/drivers/power/supply/max17042_battery.c

Source group: `group-003107-1df4ed921749`
Grouped report: `Docs/researches/groups/group-003107-1df4ed921749_research.md`

## `sources/bpf-next/drivers/power/supply/max17042_battery.c`
Purpose: multi-chip Maxim fuel-gauge driver for MAX17042/MAX17047/MAX17050/MAX17055/MAX77759, exposing a `power_supply` battery via `regmap` over I2C or as an MFD/platform subdevice. Core state lives in `struct max17042_chip`; property servicing is centralized in `max17042_get_property()`, with chip-specific init in `max17042_init_chip()` and POR-driven deferred setup via `max17042_init_worker()`. Important configuration comes from `struct max17042_platform_data` and nested `config_data`, including current-sense resistor `r_sns`, temperature/voltage limits, model tables, and POR overrides; DT parsing only fills a small subset in `max17042_get_of_pdata()`, while richer board data is expected from platform/MFD code. Integration points are the power-supply core, `regmap`, PM suspend/resume, threaded IRQ alerts, ACPI/OF/I2C/platform ID tables, and MAX77759-specific regmap access tables.

Risks/study notes: many init-time `regmap_write()` calls ignore return codes, so bad bus transactions can leave partially programmed hardware; model-table verification is only best-effort after writes. Property units are heavily register-specific and sometimes depend on `task_period` or `enable_current_sense`, so this file is worth studying alongside the platform-data header to understand scaling, thresholds, and which chips actually support `TTF`, custom tables, and POR reinitialization.
