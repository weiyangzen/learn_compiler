# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/HalHWImg8723B_RF.h

Source group: `group-003346-2fe0a7e98fd5`
Grouped report: `Docs/researches/groups/group-003346-2fe0a7e98fd5_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalHWImg8723B_RF.h`
- Purpose: declares RF image/power-table loader entry points.
- Important symbols/config: `ODM_ReadAndConfig_MP_8723B_RadioA`, `...TxPowerTrack_SDIO`, `...TXPWR_LMT`, plus declared version getters.
- Dependencies: requires `struct dm_odm_t`; corresponding visible `.c` implements loaders but not the shown version getter bodies.
- Integration role: public RF image API for PHY/ODM init.
- Risks: same potential declaration/implementation drift as the BB header.
- Study notes: the presence of SDIO-specific power-track loader matches this repository’s SDIO-oriented 8723bs driver.
