# Research: sources/bpf-next/drivers/clocksource/acpi_pm.c

Source group: `group-001196-e48083d682e5`
Grouped report: `Docs/researches/groups/group-001196-e48083d682e5_research.md`

## `sources/bpf-next/drivers/clocksource/acpi_pm.c`
- Purpose/integration: ACPI PM timer clocksource with chipset workarounds, suspend/resume callback hooks, initialization-time monotonicity/rate verification, and a `pmtmr=` boot override.
- Key points/risks/study notes: core symbols are `pmtmr_ioport`, `acpi_pm_read_verified()`, `clocksource_acpi_pm`, and PCI fixups that lower rating and switch to slow verified reads for buggy chipsets. Visible design tradeoff: only one global suspend/resume callback can be registered at a time.
