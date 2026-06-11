# Research: sources/bpf-next/drivers/acpi/acpi_adxl.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/acpi_adxl.c`
- Purpose: implements the ACPI DSM-based ADXL address translation interface, exposing memory-address component names and decode results to other kernel code.
- Important symbols: fixed path `\\_SB.ADXL`, DSM GUID/revision/function IDs, `adxl_dsm()`, exported `adxl_get_component_names()` and `adxl_decode()`, globals `params`, `adxl_count`, `adxl_component_names`.
- Dependencies/integration: depends on `_DSM` under a fixed ACPI node and the public `<linux/adxl.h>` API. It initializes at `subsys_initcall()`, so consumers can query decoded address components later.
- Risks/study notes: component-name strings are not copied; the code keeps the ACPI package object alive globally via `params`. `adxl_decode()` assumes returned package element types are usable integers and only checks package count consistency.
