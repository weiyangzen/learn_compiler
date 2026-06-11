# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/HalHWImg8723B_BB.h

Source group: `group-003346-2fe0a7e98fd5`
Grouped report: `Docs/researches/groups/group-003346-2fe0a7e98fd5_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalHWImg8723B_BB.h`
- Purpose: prototypes BB image loader entry points.
- Important symbols/config: `ODM_ReadAndConfig_MP_8723B_AGC_TAB`, `...PHY_REG`, `...PHY_REG_PG`, plus declared `ODM_GetVersion_MP_8723B_PHY_REG_PG`.
- Dependencies: requires `struct dm_odm_t`; implemented by `HalHWImg8723B_BB.c` except the visible prompt does not show `ODM_GetVersion_MP_8723B_PHY_REG_PG`.
- Integration role: public declaration surface for ODM init code.
- Risks: visible header/implementation mismatch for the version getter suggests either an omitted implementation elsewhere or dead declaration.
- Study notes: this file is thin; the meaningful content is in the corresponding `.c` arrays.
