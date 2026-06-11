# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_acpi_sar.h

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_acpi_sar.h`
Purpose: data-layout header for ACPI SAR/MTCL/flag tables.

Important symbols/configuration: limits/macros for table sizes and ACPI method names, packed structs for dynamic SAR, geo SAR, country lists (including v3 with BE bits), flags, and the aggregate `mt792x_acpi_sar`.

Dependencies/integration: consumed only by ACPI SAR parsing and users of parsed `phy->acpisar`.

Risks/study notes: this is firmware/ACPI ABI, so exact field layout matters. The include guard still says `__MT7921_ACPI_SAR_H`, which is historical naming rather than file scope.
