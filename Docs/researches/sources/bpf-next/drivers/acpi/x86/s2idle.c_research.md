# Research: sources/bpf-next/drivers/acpi/x86/s2idle.c

Source group: `group-001037-43761e4993bf`
Grouped report: `Docs/researches/groups/group-001037-43761e4993bf_research.md`

## `sources/bpf-next/drivers/acpi/x86/s2idle.c`
Purpose: x86 ACPI suspend-to-idle support centered on the Low Power S0 (`PNP0D80`) device and its vendor-specific or Microsoft `_DSM` interfaces.

Important symbols/configuration: Module params `sleep_no_lps0` and `check_lps0_constraints`. `validate_dsm()` fetches function masks for Microsoft, generic, or AMD UUIDs. `lps0_device_attach()` picks the usable `_DSM`, sets default suspend mode to `PM_SUSPEND_TO_IDLE` when FADT advertises Low Power S0 and no command-line override exists, and marks the EC GPE wake-capable. Constraint collection is split between `lpi_device_get_constraints()` and `_amd()`. `acpi_sleep_run_lps0_dsm()` dispatches entry/exit/screen state calls. `acpi_register_lps0_dev()` / `acpi_unregister_lps0_dev()` maintain `acpi_s2idle_dev_ops` callbacks.

Dependencies: ACPI scan handler, suspend core `platform_s2idle_ops`, DMI/CPU vendor detection, GUID parsing, ACPI `_DSM` evaluation, and ACPI device power-state inspection.

Integration role: Installs ACPI-specific s2idle callbacks with `s2idle_set_ops()`, wraps generic ACPI s2idle phases, and coordinates platform `_DSM` notifications with optional device-specific prepare/check/restore hooks.

Risks: AMD and non-AMD paths use different UUIDs, revisions, and function numbering; the off-by-one adjustment for some AMD HIDs is firmware-quirk-sensitive. Constraint parsing trusts package layout heavily and only partially validates object types. `lpi_constraints_table` is permanently poisoned with `ERR_PTR(-ENODATA)` after one failure.

Study notes: The entry/exit sequence is intentionally asymmetric across generic, Microsoft Modern Standby, and AMD firmware interfaces; reading the order matters more than individual function IDs.
