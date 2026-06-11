# Research: sources/bpf-next/drivers/acpi/acpi_watchdog.c

Source group: `group-001019-03bffc4238d0`
Grouped report: `Docs/researches/groups/group-001019-03bffc4238d0_research.md`

## `sources/bpf-next/drivers/acpi/acpi_watchdog.c`
- Purpose: ACPI WDAT table discovery and platform-device creation for ACPI-backed watchdogs.
- Important symbols/config: `acpi_watchdog_get_wdat()`, `acpi_has_watchdog()`, `acpi_watchdog_init()`, boot param `acpi_no_watchdog`; RTC conflict filter `acpi_watchdog_uses_rtc()`.
- Dependencies: ACPI table APIs (`acpi_get_table`, `acpi_put_table`), WDAT schema structs, Linux resource-list helpers, `platform_device_register_simple()`, optional RTC macros under `CONFIG_RTC_MC146818_LIB`.
- Integration role: decides whether ACPI watchdog should win over native watchdog drivers, merges WDAT register regions into resource arrays, then instantiates `wdat_wdt`.
- Risks: skips any WDAT with non-memory/non-IO GAS spaces; silently ignores BIOS-disabled WDAT and legacy PCI WDT descriptions; resource merging depends on `resource_union()` behavior; no stored `pdev`, so failure after registration is only logged.
- Study notes: the key policy choice is “prefer ACPI watchdog only when WDAT exists, is enabled, non-PCI, and does not touch RTC SRAM.”
