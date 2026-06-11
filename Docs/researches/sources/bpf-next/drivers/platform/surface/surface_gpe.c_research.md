# Research: sources/bpf-next/drivers/platform/surface/surface_gpe.c

Source group: `group-003078-3f3d703010e1`
Grouped report: `Docs/researches/groups/group-003078-3f3d703010e1_research.md`

## `sources/bpf-next/drivers/platform/surface/surface_gpe.c`
- Purpose: small Surface lid/GPE helper that enables wake-from-suspend on specific Intel Surface models by marking and masking the correct ACPI GPE.
- Important symbols/config: per-model `property_entry` tables define `"gpe"` values; `dmi_lid_device_table` maps DMI matches to one of those tables. PM hooks call `surface_lid_enable_wakeup()` on suspend/resume.
- Integration role: module init performs DMI gating, registers a synthetic platform driver/device pair, and attaches a software node carrying the chosen GPE property.
- Dependencies: ACPI GPE helpers (`acpi_mark_gpe_for_wake`, `acpi_enable_gpe`, `acpi_set_gpe_wake_mask`), DMI matching, firmware-node software nodes.
- Risks: device support is entirely table-driven; missing or wrong GPE numbers will silently make lid wake fail. Probe converts ACPI errors to `-EINVAL`, so diagnosis relies on logs.
- Study notes: this is build-time independent from SSAM; the key thing to inspect alongside it is the DMI coverage table and the synthetic platform-device pattern.
