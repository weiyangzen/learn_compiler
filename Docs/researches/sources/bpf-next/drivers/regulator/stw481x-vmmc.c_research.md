# Research: sources/bpf-next/drivers/regulator/stw481x-vmmc.c

Source group: `group-003132-4d4b891def3e`
Grouped report: `Docs/researches/groups/group-003132-4d4b891def3e_research.md`

## `sources/bpf-next/drivers/regulator/stw481x-vmmc.c`
- Purpose: single-rail VMMC regulator driver for STw4810/STw4811.
- Key symbols/config: static voltage table of eight selector values; descriptor uses `STW_CONF1` for both enable and voltage selection, with `enable_mask` including both `PDN_VMMC` and `MMC_LS_STATUS`; probe first clears `STW_CONF2_VMMC_EXT` to disable external VMMC source.
- Dependencies/integration/risk notes: platform driver consumes `struct stw481x *` from platform data and uses its `regmap`; integration is narrow and DT-compatible via `of_get_regulator_init_data()`; risk is that the external/internal source handoff is hard-coded at probe, so board-specific expectations must match this behavior.
