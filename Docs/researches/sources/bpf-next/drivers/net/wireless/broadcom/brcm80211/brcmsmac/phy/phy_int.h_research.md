# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_int.h

Source group: `group-002790-aab9ff428055`
Grouped report: `Docs/researches/groups/group-002790-aab9ff428055_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_int.h`
- Purpose: internal PHY header containing private constants, macros, state structs, backend hooks, and internal helper prototypes.
- Important symbols/configuration: `ISNPHY`/`ISLCNPHY`, the `TXP_*` rate index layout, noise/calibration timing constants, `PHY_PERICAL_MPHASE_PENDING`, measurement-hold macros, `struct shared_phy`, `struct brcms_phy_pub`, `struct phy_func_ptr`, and the large mutable `struct brcms_phy`.
- Dependencies: includes shared type/utility headers and declares the private contract used across common code, NPHY code, and LCNPHY code.
- Integration role: this is the core data model. `struct brcms_phy` carries public identity, board/SROM-derived power data, calibration caches, timer state, SHM-facing power arrays, and backend-specific union members. `phy_func_ptr` is the runtime dispatch layer that makes `phy_cmn.c` generic.
- Risks: `struct brcms_phy` is very large and stateful, so partial initialization bugs are plausible. Many constants are magic indices into rate tables, register tables, or firmware SHM and must remain synchronized. Several macros hide stateful policy (`SCAN_INPROG_PHY`, `PHY_MUTED`, etc.), so call-site meaning depends on `measure_hold`.
- Study notes: read this header before following implementation. The most useful anchors are `struct brcms_phy`, `struct shared_phy`, and the tx-power/noise/calibration constants because they explain most fields referenced in `phy_cmn.c` and `phy_lcn.c`.
