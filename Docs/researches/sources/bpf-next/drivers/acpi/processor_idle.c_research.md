# Research: sources/bpf-next/drivers/acpi/processor_idle.c

Source group: `group-001035-a7bb044cdb0c`
Grouped report: `Docs/researches/groups/group-001035-a7bb044cdb0c_research.md`

## `sources/bpf-next/drivers/acpi/processor_idle.c`
- Purpose: ACPI cpuidle backend implementing classic C-states (`_CST`/FADT/PBLK) and hierarchical LPI states (`_LPI`), plus cpuidle driver/device registration and hotplug/state-refresh flows.
- Important symbols/configuration: module params `max_cstate`, `nocst`, `bm_check_disable`, `latency_factor`; `acpi_processor_get_power_info()` prefers LPI then falls back to C-states; `acpi_processor_register_idle_driver()` and `acpi_processor_power_init()` bind ACPI power info into `cpuidle`; weak arch hooks include `acpi_processor_ffh_lpi_probe()` / `acpi_processor_ffh_lpi_enter()`.
- Dependencies: cpuidle core, ACPICA object evaluation, x86 APIC/TSC quirks, DMI-based firmware workarounds, context tracking, and architecture-specific FFH/LPI entry helpers.
- Integration role: provides the ACPI-owned cpuidle driver (`acpi_idle_driver`) used when native idle drivers do not take over; also reinitializes all cpuidle devices on ACPI power-state change notifications.
- Risks: `acpi_cst_latency_sort()` swaps only `latency` fields, not full state records, so a firmware “out of order” workaround can decouple latency from the matching entry method/address/description; many code paths trust firmware-provided state encodings and hierarchy depth with only partial validation.
- Study notes: there are two major models here: legacy `struct acpi_processor_cx` states indexed by ACPI C-state number, and flattened `struct acpi_lpi_state` composites built from processor/container `_LPI` packages; C3 handling is tightly coupled to bus-master arbitration and timer-broadcast rules.
