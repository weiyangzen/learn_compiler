# Research: sources/bpf-next/drivers/platform/x86/intel/int3472/common.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/int3472/common.c`
- Purpose: shared ACPI parsing helpers for INT3472 drivers.
- Important symbols: `skl_int3472_get_acpi_buffer()`, `skl_int3472_fill_cldb()`, `skl_int3472_get_sensor_adev_and_name()`, all exported under namespace `INTEL_INT3472`.
- Dependencies/integration: ACPI buffer objects, dependent consumer lookup, devm-allocated sensor I2C name string.
- Risks/study notes: `CLDB` larger than expected is treated as fatal; caller must manage returned ACPI device ref from `get_sensor_adev_and_name()`.
