# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/acpi.h

Source group: `group-002737-286b2596407b`
Grouped report: `Docs/researches/groups/group-002737-286b2596407b_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/acpi.h`
- Purpose: shared ACPI DSM contract for ath12k. It defines DSM function indices, feature-bit masks, version/enable byte constants, payload sizes/offsets, helper macros, and the public ACPI helper API.
- Important symbols/config: function IDs such as `ATH12K_ACPI_DSM_FUNC_BIOS_SAR`, `..._GEO_OFFSET`, `..._TAS_CFG`, `..._TAS_DATA`; feature bits like `ATH12K_ACPI_FUNC_BIT_*`; payload geometry constants such as `ATH12K_ACPI_DSM_TAS_DATA_SIZE`, `ATH12K_ACPI_DSM_BIOS_SAR_DATA_SIZE`, `ATH12K_ACPI_DSM_CCA_DATA_SIZE`; and the `CONFIG_ACPI` stubbed API surface.
- Dependencies/integration: included by `acpi.c` and any core code that needs to query ACPI-derived policy (`disable_rfkill`, `disable_11be`, BDF variant support). The constants here are tightly coupled to the parsing and WMI transmission logic in `acpi.c`.
- Risks: many offsets/sizes are “magic numbers” representing firmware/BIOS table layouts; changing one without the others will break parsing. The helper macro name `ATH12K_ACPI_CHEK_BIT_VALID` contains a typo, so searches for “CHECK” will miss it.
- Study notes: this header is effectively the schema for the DSM payloads handled in `acpi.c`; keep it paired with that file when auditing table-format changes.
