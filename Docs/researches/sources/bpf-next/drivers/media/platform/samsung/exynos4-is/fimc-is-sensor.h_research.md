# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-is-sensor.h

Source group: `group-002210-34cd4b755750`
Grouped report: `Docs/researches/groups/group-002210-34cd4b755750_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-is-sensor.h`
Purpose: sensor metadata definitions for FIMC-IS. Important symbols/configuration: sensor IDs, bus IDs, `sensor_drv_data`, and `fimc_is_sensor` with `drvdata`, `i2c_bus`, and `test_pattern`. Dependencies: OF and basic types. Integration role: shared description used by sensor matching, parameter setup, and sensor-open firmware commands. Risks/study notes: enum advertises more sensors than the visible matching table supports; width/height constants are sensor-specific but not directly used in the visible code subset.
