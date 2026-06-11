# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/HalPhyRf_8723B.c

Source group: `group-003346-2fe0a7e98fd5`
Grouped report: `Docs/researches/groups/group-003346-2fe0a7e98fd5_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/HalPhyRf_8723B.c`
- Purpose: 8723B-specific RF calibration implementation: Tx power tracking, IQK, LCK, IQ compensation save/restore, and antenna-path-sensitive IQK flows.
- Important symbols/config: `ConfigureTxpowerTrack_8723B`; `ODM_TxPwrTrackSetPwr_8723B`; `GetDeltaSwingTable_8723B`; large IQK pipeline through `PHY_IQCalibrate_8723B`, `phy_IQCalibrate_8723B`, `phy_PathA/B_*IQK*`, similarity comparison, and matrix fill helpers; extensive use of fixed BB/RF registers (`0x948`, `0x764`, `rTx_IQK`, `rOFDM0_*`, RF `0xed`, `0x43`, etc.).
- Dependencies: `drv_types.h`, `odm_precomp.h`, ODM calibration structs, PHY/RTW register I/O helpers, RF/BB register constants, swing tables such as `OFDMSwingTable_New` and `CCKSwingTable_*`.
- Integration role: this is the chip backend used by `HalPhyRf.c` and presumably invoked during PHY init/recalibration and coexistence-sensitive tuning.
- Risks: highly hardware-specific sequences with delays and magic thresholds; many operations temporarily force `GNT_BT`/antenna paths, so coexistence interaction is delicate; restore paths are complex and stateful; several static helpers have names similar but not identical to declarations in the header.
- Study notes: split study into two halves: temperature power tracking (`ConfigureTxpowerTrack_8723B`, `ODM_TxPwrTrackSetPwr_8723B`) and IQK/LCK calibration (`PHY_IQCalibrate_8723B`, `PHY_LCCalibrate_8723B`).
