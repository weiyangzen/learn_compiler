# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c

Source group: `group-001602-fd73aa1e8370`
Grouped report: `Docs/researches/groups/group-001602-fd73aa1e8370_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`

Purpose: SMU11.0.7+ backend for Sienna Cichlid and close derivatives (Navy Flounder, Dimgrey Cavefish, Beige Goby). It extends the Navi10 pattern with newer firmware tables, multi-generation metrics formats, ECC/STB support, GPO control, SmartShift reporting, mode1/mode2 reset support, and Beige Goby PPTable layout differences.

Important symbols/configuration:
- `GET_PPTABLE_MEMBER` abstracts two PPTable layouts (`PPTable_t` vs `PPTable_beige_goby_t`) and is central to most field access.
- Mapping tables mirror the Navi10 design but add newer concepts: `FEATURE_DPM_FCLK`, `FEATURE_DPM_GFX_GPO`, `FEATURE_MM_DPM_PG`, `TAB_MAP(ECCINFO)`, extra VCLK/DCLK lanes, and reset/GPO/USB messages in `sienna_cichlid_message_map`.
- `get_table_size()` and `sienna_cichlid_setup_pptable()` control PPTable storage/import, including a later OEM quirk patch (`sienna_cichlid_patch_pptable_quirk`) that rewrites `BoardReserved` / `FreqTableGfx` for specific ASUS boards.
- Metrics logic is more complex than Navi10: `sienna_cichlid_get_smu_metrics_data` and `sienna_cichlid_get_gpu_metrics` switch among base/V2/V3 external metrics by IP version and SMC firmware thresholds, and also derive SmartShift percentages and unique IDs.
- Added subsystems include ECC table export (`sienna_cichlid_get_ecc_info`), STB FIFO setup/collection (`sienna_cichlid_stb_init`, `sienna_cichlid_stb_get_data_direct`), GPO control (`sienna_cichlid_gpo_control`), and PMFW mode2 reset (`sienna_cichlid_mode2_reset`).

Dependencies/integration role:
- Shares the same common SMU11 helper stack as Navi10, but also depends on `amdgpu_ras.h`, external metrics/ECC structures from `smu_v11_0_7_*`, and PCI/PSP state for reset handling.
- The `sienna_cichlid_ppt_funcs` table is the runtime integration contract. Compared with Navi10 it adds `mode1_reset_is_support`, `mode1_reset`, `gpo_control`, `stb_collect_info`, `get_ecc_info`, `get_unique_id`, and `mode2_reset`.
- It adapts multi-instance VCN/JPEG power gating and clocks, uses MM_DPM_PG instead of separate VCN/JPEG feature bits, and exposes different FRU/RAS EEPROM bus assignments.

Risks:
- The Beige Goby dual-layout abstraction is pointer-arithmetic based; any struct drift would corrupt field interpretation across many helpers.
- Firmware-version branching is pervasive; wrong thresholds could misread external metrics, disable features, or expose bogus telemetry.
- OEM quirk patching mutates imported PPTable data in-driver, which is powerful but easy to regress for board-specific behavior.
- Reset, STB, and ECC paths are privileged firmware/hardware interfaces; failures here affect reliability, observability, and recovery rather than only telemetry.

Study notes:
- This file is best read as “Navi10 plus second-generation SMU11 capabilities.”
- Focus first on `GET_PPTABLE_MEMBER`, metrics version selection, and the expanded `pptable_funcs`; those explain most of the structural differences from Navi10.
- The VCN/DCLK/VCLK multi-instance handling and external metrics container are the biggest mechanical changes versus older ASIC support.
