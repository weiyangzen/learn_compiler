# Research: sources/bpf-next/drivers/acpi/sysfs.c

Source group: `group-001036-2f8062dbe2c5`
Grouped report: `Docs/researches/groups/group-001036-2f8062dbe2c5_research.md`

## `sources/bpf-next/drivers/acpi/sysfs.c`
- Purpose: builds ACPI-facing sysfs and module-parameter interfaces for debugging, ACPI table exposure, interrupt statistics, hotplug profiles, and basic firmware metadata.
- Important symbols/configuration: debug parameter callbacks for `debug_layer`, `debug_level`, `trace_*`; table sysfs objects via `acpi_table_attr` and `acpi_sysfs_table_handler()`; raw data exposure for BERT/CCEL regions through `acpi_data_attr`; interrupt stats machinery (`all_counters`, `counter_show()/counter_set()`, global event handler, `acpi_mask_gpe=` boot param); hotplug profile kobjects exposing per-handler `enabled`.
- Dependencies/integration: depends on `acpi_kobj`, ACPICA table/event APIs, sysfs/kobject/bin_attribute infrastructure, and `acpi_scan_hotplug_enabled()` from scan code.
- Risks/study notes: several sysfs nodes have operational side effects such as enabling/disabling/masking GPEs or fixed events; interrupt counters are dynamically sized from `acpi_current_gpe_count`; table-data files map firmware memory directly with `acpi_os_map_iomem()`, so validation is limited to table-reported sizes/addresses.
