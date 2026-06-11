# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_umc.c

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_umc.c`
Purpose: UMC bad-page lifecycle manager covering MCA-to-record conversion, deduplicated logging, pending-bank replay across reset, RAM/ROM bad-page stores, EEPROM sync, and address/bank translation dispatch. Important symbols: `ras_umc_log_bad_bank`, `ras_umc_handle_bad_pages`, `ras_umc_load_bad_pages`, `ras_umc_save_bad_pages`, `ras_umc_translate_soc_pa_and_bank`; depends on UMC IP ops, EEPROM or firmware-EEPROM backends, PSP address query support, and `ras_core_event_notify`; integration role is the core retirement pipeline between ECC discovery and persistent bad-page reservation; risks: dedup keys are page-PFN based and heavily depend on correct NPS reconstruction, and ROM/RAM bad-page arrays are manually resized/copy-managed rather than using higher-level containers.
