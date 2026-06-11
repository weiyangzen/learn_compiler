# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/regulatory.c

Source group: `group-002812-1184ddbc707f`
Grouped report: `Docs/researches/groups/group-002812-1184ddbc707f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/regulatory.c`
- Purpose: loads BIOS/UEFI regulatory tables and programs firmware with SAR, geo-SAR, SGOM, PPAG, LARI, AP-type, and TAS configuration.
- BIOS/firmware integration: `iwl_mld_get_bios_tables()` gathers PPAG/WRDS/EWRD/WGDS/UATS/UNEB/phy-filter data, logs absence without hard-failing most cases, and enforces the “WGDS requires WRDS” invariant.
- Important ABI/version handling: `iwl_mld_geo_sar_init()`, `iwl_mld_config_sar_profile()`, `iwl_mld_ppag_send_cmd()`, and `iwl_mld_configure_lari()` all branch on firmware command version and sometimes BIOS-supported revision, filling different command layouts accordingly.
- Configuration flow: `iwl_mld_init_sar()` chooses default chain profiles and then initializes geo SAR; `iwl_mld_init_sgom()`, `iwl_mld_init_ppag()`, `iwl_mld_init_ap_type_tables()`, and `iwl_mld_init_tas()` each push one firmware programming stage if prerequisite BIOS or capability data exists.
- Dependencies: regulatory helpers from `fw/regulatory.h`, ACPI/UEFI DSM readers, DMI vendor checks for TAS approval, and multiple firmware groups/commands.
- Risks/study notes: this file is heavily ABI-sensitive. Many “unsupported version” branches `WARN` and fail. Several commands silently no-op on absent tables/unsupported policies, so tracing actual programmed state requires watching both BIOS data presence and firmware command versions.
