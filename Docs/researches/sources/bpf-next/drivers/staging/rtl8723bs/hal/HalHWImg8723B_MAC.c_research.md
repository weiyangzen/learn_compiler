# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/HalHWImg8723B_MAC.c

Source group: `group-003346-2fe0a7e98fd5`
Grouped report: `Docs/researches/groups/group-003346-2fe0a7e98fd5_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalHWImg8723B_MAC.c`
- Purpose: embeds and applies the 8723B MAC register initialization image.
- Important symbols/config: `Array_MP_8723B_MAC_REG`; same `CheckPositive()` conditional matching logic as BB/RF image loaders; `ODM_ReadAndConfig_MP_8723B_MAC_REG`.
- Dependencies: ODM parser/config helpers from `odm_precomp.h`, especially `odm_ConfigMAC_8723B`.
- Integration role: one-time MAC programming during hardware init.
- Risks: all hardware semantics are hard-coded register bytes; conditional branch parser shares the same fragility as the BB image loaders.
- Study notes: compared with the BB file, this one is simpler because it only carries one image table.
