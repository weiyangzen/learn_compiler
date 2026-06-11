# Research: sources/bpf-next/drivers/acpi/device_pm.c

Source group: `group-001031-c2b46ce883b1`
Grouped report: `Docs/researches/groups/group-001031-c2b46ce883b1_research.md`

## `sources/bpf-next/drivers/acpi/device_pm.c`
- Core ACPI device power-management layer: interprets `_PSC`, `_PSx`, `_SxD`, `_SxW`, `_S0W`, power resources, wake GPEs, and then exposes generic runtime/system PM hooks through `acpi_general_pm_domain`.
- Important symbols are `acpi_device_get_power()`, `acpi_device_set_power()`, `acpi_bus_init_power()`, wakeup helpers (`acpi_add_pm_notifier()`, `acpi_pm_set_device_wakeup()`), PM-domain attach/detach (`acpi_dev_pm_attach()/detach()`), and the many `acpi_subsys_*` callbacks.
- Integration/risk notes: this is the glue between ACPI firmware policy and the kernel PM core; behavior is heavily method- and flag-dependent, only the first physical node of a shared companion gets the generic domain, and missing/incorrect firmware methods can silently force fallback assumptions like treating unknown state as D0.
