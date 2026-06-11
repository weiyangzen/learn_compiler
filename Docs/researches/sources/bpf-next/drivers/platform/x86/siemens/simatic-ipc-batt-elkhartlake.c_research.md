# Research: sources/bpf-next/drivers/platform/x86/siemens/simatic-ipc-batt-elkhartlake.c

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/siemens/simatic-ipc-batt-elkhartlake.c`
- Purpose: Elkhart Lake-specific adapter for Siemens CMOS battery monitoring.
- Important symbols/configuration: `simatic_ipc_batt_gpio_table_bx_21a` maps battery GPIOs on ACPI GPIO controllers `INTC1020:04` and `INTC1020:01`; probe/remove delegate to common helpers.
- Dependencies/integration: common battery core plus Elkhart Lake pinctrl driver.
- Risks: same hardcoded-GPIO caveat as the Apollo Lake adapter.
- Study notes: identical pattern to the Apollo Lake variant, differing only in the lookup table.
