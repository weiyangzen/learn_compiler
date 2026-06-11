# Research: sources/bpf-next/drivers/power/supply/da9052-battery.c

Source group: `group-003105-f926060856c1`
Grouped report: `Docs/researches/groups/group-003105-f926060856c1_research.md`

## `sources/bpf-next/drivers/power/supply/da9052-battery.c`
- DA9052 PMIC battery driver that infers charge status from status bits and charging current, estimates capacity from voltage/temperature lookup tables, and exposes battery health/presence/temperature through the power-supply class.
- Important symbols are `da9052_bat_check_status()`, `da9052_bat_read_capacity()`, the large `vc_tbl` temperature-voltage-capacity tables, and `da9052_USB_current_notifier()`, which programs USB current limits through indexed chip-specific tables.
- Integration is via DA9052 MFD APIs, platform data, and six requested PMIC IRQs; main risks are a suspicious table-index selection condition in `da9052_determine_vc_tbl_index()`, on-demand property reads that can fail directly from ADC/register access, and mutation of the global `psy_desc.use_for_apm` template at probe time.
