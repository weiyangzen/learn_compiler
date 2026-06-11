# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/acpi.c

Source group: `group-002737-286b2596407b`
Grouped report: `Docs/researches/groups/group-002737-286b2596407b_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/acpi.c`
- Purpose: ACPI DSM integration for ath12k. It reads BIOS/platform-provided WLAN settings from ACPI, validates them, stores them in `ab->acpi`, pushes selected tables to firmware via WMI BIOS commands, and reacts to runtime ACPI notifications.
- Important symbols/config: `ath12k_acpi_dsm_get_data()` is the core parser/dispatcher for DSM functions and object types; `ath12k_acpi_set_power_limit()`, `ath12k_acpi_set_bios_sar_power()`, `ath12k_acpi_set_bios_sar_params()`, and `ath12k_acpi_set_tas_params()` push validated data to firmware; `ath12k_acpi_start()` probes supported DSM functions and sets feature booleans; `ath12k_acpi_set_dsm_func()` transmits enabled tables after firmware is ready; `ath12k_acpi_check_bdf_variant_name()` extracts a BDF extension string into QMI target state.
- Dependencies/integration: depends on Linux ACPI DSM APIs, `struct ath12k_base` ACPI/QMI/WMI fields, and WMI helpers such as `ath12k_wmi_set_bios_cmd()`, `ath12k_wmi_set_bios_sar_cmd()`, and `ath12k_wmi_set_bios_geo_cmd()`. Integration role is platform policy injection: TAS, BIOS SAR/GEO, CCA threshold, band-edge power, RFKill/11be disable bits, and optional firmware BDF variant naming.
- Risks: object validation is strict and size/version based, so firmware/BIOS format skew fails hard. The notification handler looks suspicious: it treats `event == ATH12K_ACPI_NOTIFY_EVENT` as “unknown” and returns, which reads inverted for a named expected event constant. In the string DSM path, the code validates `obj->string.length` but copies `obj->buffer.length`, which relies on ACPI union layout and deserves review.
- Study notes: the file has two phases. `ath12k_acpi_start()` discovers and caches DSM data/feature flags early; `ath12k_acpi_set_dsm_func()` later pushes selected parameters into firmware. TAS support suppresses the BIOS SAR enable path, so those features are intentionally prioritized rather than merged.
