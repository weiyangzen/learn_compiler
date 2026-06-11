# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_RegConfig8723B.c

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_RegConfig8723B.c`
Low-level helpers used by generated register-image code. It writes RF, MAC, BB AGC, BB PHY, PHY_REG_PG, and TX-power-limit records, with special-case delays and retry loops for problematic RF registers `0xb6` and `0xb2`. Important symbols are `odm_ConfigRFReg_8723B`, `odm_ConfigRF_RadioA_8723B`, `odm_ConfigMAC_8723B`, `odm_ConfigBB_PHY_REG_PG_8723B`, and `odm_ConfigBB_TXPWR_LMT_8723B`. Dependencies: PHY/RF accessors and the power-by-rate/power-limit storage helpers from `hal_com_phycfg.c`. Integration role: execution backend for the generated `HalHWImg8723B_*` tables. Risks/study notes: delay tokens like `0xfe`/`0xfd` are encoded in the data stream rather than typed, so table correctness is critical.
