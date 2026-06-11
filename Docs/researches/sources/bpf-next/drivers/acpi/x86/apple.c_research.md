# Research: sources/bpf-next/drivers/acpi/x86/apple.c

Source group: `group-001037-43761e4993bf`
Grouped report: `Docs/researches/groups/group-001037-43761e4993bf_research.md`

## `sources/bpf-next/drivers/acpi/x86/apple.c`
Purpose: Converts Apple-specific ACPI `_DSM` properties into standard `_DSD`-style property packages attached to the device’s primary fwnode.

Important symbols/configuration: `apple_prp_guid` identifies Apple’s property `_DSM`. `acpi_extract_apple_properties()` first checks protocol version via function 0 expecting buffer byte `3`, then fetches package data via function 1. It filters valid alternating key/value pairs, repacks them into nested 2-element ACPI packages, stores them in `adev->data.pointer`, and publishes them with `acpi_data_add_props()`.

Dependencies: `x86_apple_machine` gate, ACPI `_DSM` evaluation, bitmap helpers for validity tracking, ACPI object allocation APIs, and fwnode property plumbing.

Integration role: Bridges Apple firmware conventions into generic Linux property consumption so downstream drivers can use standard property APIs rather than Apple-specific `_DSM` parsing.

Risks: Ownership is subtle: `adev->data.pointer` is reassigned to allocated ACPI objects, so lifecycle must match ACPI device lifetime. Invalid property types are silently skipped except for informational logging. The conversion assumes Apple’s alternating key/value package format.

Study notes: Supported value types are only integer, buffer, and string; anything else is dropped during normalization.
