# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_uc_fw.c

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_uc_fw.c`
- Purpose: firmware selection, override, request, header parsing, version validation, BO copy, and DMA upload logic for GuC/HuC/GSC firmware.
- Important symbols: platform firmware tables/macros (`XE_GUC_FIRMWARE_DEFS`, `XE_HUC_FIRMWARE_DEFS`, `XE_GSC_FIRMWARE_DEFS`), selector/override helpers (`uc_fw_auto_select`, `uc_fw_override`, `uc_fw_vf_override`), parsers (`parse_css_header`, `parse_cpd_header`, `parse_gsc_layout`), fetch/copy/upload pipeline (`uc_fw_request`, `uc_fw_copy`, `xe_uc_fw_init`, `uc_fw_xfer`, `xe_uc_fw_upload`), and version enforcement (`xe_uc_fw_check_version_requirements`).
- Dependencies/integration: uses firmware loader APIs, Xe BO creation, MMIO DMA registers, GT/platform metadata, SR-IOV VF version bootstrap, and ABI structs from `xe_uc_fw_abi.h`. It is the core firmware state machine backend behind higher-level GuC/HuC/GSC init code.
- Risks/study notes: this file mixes policy and binary parsing, so format mistakes are high impact. Version checks distinguish “required exact” full MMP matching for force-probe/new platforms vs major-only compatibility for supported platforms. GSC/HuC parsing supports both CSS and CPD/GSC layouts. DMA upload assumes force-wake held and copies only CSS header plus uCode into WOPCM, not the whole blob.
