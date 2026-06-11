# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/HalPhyRf_8723B.h

Source group: `group-003346-2fe0a7e98fd5`
Grouped report: `Docs/researches/groups/group-003346-2fe0a7e98fd5_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalPhyRf_8723B.h`
- Purpose: declares 8723B RF calibration constants and chip-specific entry points.
- Important symbols/config: timing/count constants (`IQK_DELAY_TIME_8723B`, `AVG_THERMAL_NUM_8723B`, `RF_T_METER_8723B`); prototypes for Tx power track config, IQK/LCK, and some internal helper-like names.
- Dependencies: paired with `HalPhyRf_8723B.c`; uses generic `txpwrtrack_cfg` and adapter/ODM types.
- Integration role: chip-specific public header consumed by generic RF code and probably PHY init code.
- Risks: visible declarations like `_PHY_SaveADDARegisters_8723B` differ in naming from visible static definitions (`_PHY_SaveADDARegisters8723B`), so not every declaration obviously maps to a visible exported symbol here.
- Study notes: treat this as an index of calibration capabilities rather than a complete API guarantee.
