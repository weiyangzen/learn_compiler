# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_acpi_sar.c

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_acpi_sar.c`
Purpose: ACPI SAR/MTCL table loader and interpreter for dynamic/geo power limits and country-list-derived 6 GHz/5.9 GHz/11be config.

Important symbols/configuration: `mt792x_acpi_read()` reads ACPI package objects into byte tables; `mt792x_init_acpi_sar()` populates `phy.acpisar`; `mt792x_init_acpi_sar_power()` applies default or clipped SAR powers per cfg80211 range; `mt792x_acpi_get_flags()` translates ACPI flags into chip command bits; `mt792x_acpi_get_mtcl_conf()` combines v3 BE map and legacy 6G/5.9G map into one config word.

Dependencies/integration: depends on struct layouts from `mt792x_acpi_sar.h`, device region from cfg80211, and consumers in regulatory/tx power code.

Risks/study notes: table parsing is versioned and partially optional, with silent fallback to NULL tables. The MTCL return value is a packed bitfield interpreted elsewhere, so follow both producer and consumer when studying regulatory behavior.
