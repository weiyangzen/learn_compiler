# Research: sources/bpf-next/drivers/platform/x86/intel/int3472/discrete.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/int3472/discrete.c`
- Purpose: main driver for discrete INT3472 camera controllers that map ACPI GPIO resources into sensor GPIOs, clocks, LEDs, and regulators.
- Important symbols: GPIO `_DSM` GUIDs, `int3472_get_con_id_and_polarity()`, `skl_int3472_handle_gpio_resources()`, `int3472_discrete_parse_crs()`.
- Dependencies/integration: ACPI resource walking, temporary GPIO lookup tables, helper modules from `clk_and_regulator.c` and `led.c`, DMI quirks.
- Risks/study notes: firmware is inconsistent enough that GPIO type remapping and polarity inversion are platform-specific; the driver increments `ngpios` per resource to align with `_DSM` function numbering, so ordering matters.
