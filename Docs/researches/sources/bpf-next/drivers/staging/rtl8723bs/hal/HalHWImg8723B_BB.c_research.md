# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/HalHWImg8723B_BB.c

Source group: `group-003346-2fe0a7e98fd5`
Grouped report: `Docs/researches/groups/group-003346-2fe0a7e98fd5_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalHWImg8723B_BB.c`
- Purpose: embeds baseband initialization images for 8723B: AGC table, PHY register table, and PHY page/register overrides.
- Important symbols/config: `CheckPositive()` gates conditional config blocks against ODM board/cut/package/interface metadata; arrays `Array_MP_8723B_AGC_TAB`, `Array_MP_8723B_PHY_REG`, `Array_MP_8723B_PHY_REG_PG`; loaders `ODM_ReadAndConfig_MP_8723B_*`.
- Dependencies: uses ODM helpers/macros from `odm_precomp.h`, including `odm_ConfigBB_*`, `READ_NEXT_PAIR`, `COND_ELSE`, `COND_ENDIF`, `ARRAY_SIZE`.
- Integration role: this is static hardware bring-up data consumed by ODM/PHY initialization, not runtime logic.
- Risks: register images are opaque magic data; conditional parser correctness depends on external macros; mismatched array contents can silently misprogram hardware.
- Study notes: the arrays are the real payload; the loader loops are generic parsers reused across multiple image files.
