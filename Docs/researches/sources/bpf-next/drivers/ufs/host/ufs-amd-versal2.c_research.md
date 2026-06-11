# Research: sources/bpf-next/drivers/ufs/host/ufs-amd-versal2.c

Source group: `group-003395-2cd3d8dfa68f`
Grouped report: `Docs/researches/groups/group-003395-2cd3d8dfa68f_research.md`

## `sources/bpf-next/drivers/ufs/host/ufs-amd-versal2.c`
- Purpose: AMD Versal Gen 2 platform glue on top of the DWC UFS core, with heavy PHY bring-up and firmware-assisted calibration.
- Important symbols: `ufs_versal2_host` stores resets, host clock, and per-lane ATT/CTLE calibration bytes; PHY register access is tunneled through DME in `ufs_versal2_phy_reg_write/read()`. Major flows are `ufs_versal2_phy_init()`, `ufs_versal2_setup_phy()`, `ufs_versal2_enable_phy()`, `ufs_versal2_phy_ratesel()`, and `ufs_versal2_pwr_change_notify()`.
- Dependencies: uses ZynqMP firmware calls (`zynqmp_pm_*`) for config-ready/SRAM-init/calibration, DWC-specific MIB/register macros from `ufshci-dwc.h`, reset controls `"host"` and `"phy"`, and the generic platform framework.
- Integration role: hooks PHY init into `hce_enable_notify(POST_CHANGE)`, programs DWC `HCLKDIV` during link startup, and customizes power-mode transitions including fallback to slow mode on uncalibrated parts.
- Risks: probe match data is defined but not actually consumed in `ufs_versal2_probe()`; multiple wait loops depend on firmware signals and can timeout at boot or rate change; `lane_tx` is reused for RX override loops in `pwr_change_notify()`, so asymmetric lane cases would be fragile.
- Study notes: visible design assumes firmware owns part of PHY state and Linux drives the remaining per-lane analog overrides through DME shadow registers.
