# Research: sources/bpf-next/drivers/acpi/x86/blacklist.c

Source group: `group-001037-43761e4993bf`
Grouped report: `Docs/researches/groups/group-001037-43761e4993bf_research.md`

## `sources/bpf-next/drivers/acpi/x86/blacklist.c`
Purpose: Early ACPI platform blacklist and DMI-triggered `_REV` override policy.

Important symbols/configuration: `acpi_blacklist[]` matches broken BIOS signatures via OEM/table IDs and revisions. `acpi_blacklisted()` reports known bad firmware, returns whether the error is non-recoverable, calls `early_acpi_osi_init()`, and then applies DMI `_REV` overrides via `acpi_rev_dmi_table[]` if configured. `dmi_enable_rev_override()` logs and calls `acpi_rev_override_setup(NULL)`.

Dependencies: ACPI platform signature matching, DMI matching, optional `CONFIG_ACPI_REV_OVERRIDE_POSSIBLE`, and early ACPI initialization flow.

Integration role: Runs very early to decide whether ACPI should proceed and to apply machine-specific `_REV=5` behavior for systems whose firmware depends on it.

Risks: Static blacklist entries are inherently stale-prone and conservative. `_REV` override is a compatibility quirk that may change firmware behavior beyond the intended subsystem.

Study notes: The file separates “hard” blacklist decisions from softer DMI fixes; a machine can avoid blacklist failure yet still get `_REV` quirks.
