# Research: sources/bpf-next/drivers/hid/i2c-hid/i2c-hid-acpi.c

Source group: `group-001868-b3919bb501b0`
Grouped report: `Docs/researches/groups/group-001868-b3919bb501b0_research.md`

## `sources/bpf-next/drivers/hid/i2c-hid/i2c-hid-acpi.c`
- Purpose: ACPI-specific probe/shutdown wrapper for HID-over-I2C devices.
- Important symbols: `struct i2c_hid_acpi` embeds `struct i2chid_ops` plus the ACPI companion device; `i2c_hid_acpi_blacklist[]` blocks known bogus PNP0C50 claimants; `i2c_hid_guid` identifies the ACPI `_DSM` used to fetch the HID descriptor address; `i2c_hid_acpi_get_descriptor()` performs that `_DSM` call.
- Dependencies: ACPI subsystem, I2C client probing, common `i2c-hid.h` core interface, and `i2c_hid_core_probe/remove/shutdown` plus `i2c_hid_core_pm`.
- Integration role: Platform glue. It extracts the HID descriptor address from firmware, fixes device power state, and then hands off to `i2c_hid_core_probe()` with ACPI-specific `restore_sequence` and `shutdown_tail` callbacks.
- Risks: The descriptor-address path depends entirely on firmware `_DSM` correctness; failure returns `-ENODEV`. `i2c_hid_acpi_restore_sequence()` calls `i2c_hid_acpi_get_descriptor()` but ignores the returned address, so its value is meaningful only if the side effect matters to firmware/power sequencing. Blacklist maintenance is critical because misidentified PNP0C50 devices can otherwise bind incorrectly.
- Study notes: This file is intentionally thin; the real transport logic is in unseen `i2c-hid-core`. The key ACPI-specific behavior here is `_DSM` descriptor discovery plus power-management hooks.
