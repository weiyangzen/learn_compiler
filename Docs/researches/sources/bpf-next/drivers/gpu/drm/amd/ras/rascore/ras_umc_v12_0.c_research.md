# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_umc_v12_0.c

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_umc_v12_0.c`
Purpose: concrete UMC v12 address-translation and bad-page expansion logic, including MCA-to-PA conversion, NPS-aware row-page derivation, bank-hash reversal, and SOC-PA/bank translation. Important symbols: `umc_v12_0_channel_idx_tbl`, `umc_v12_0_ma2na_mapping`, `lookup_bad_pages_in_a_row`, `umc_v12_0_bank_to_eeprom_record`, `umc_v12_convert_ma_to_pa`, `ras_umc_func_v12_0`; depends on many hardware-specific bit macros from `ras_umc_v12_0.h`, optional PSP TA address queries, and current NPS/VRAM type; integration role is the hardware-specific implementation plugged into generic UMC logic; risks: the algorithm is table/bit-manipulation heavy and only explicitly supports selected NPS modes (`1/2/4/8`), so this is the highest-value file to study when validating retirement correctness.
