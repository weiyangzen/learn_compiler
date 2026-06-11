# Research: sources/bpf-next/drivers/net/phy/bcm-cygnus.c

Source group: `group-002692-70331273f5bb`
Grouped report: `Docs/researches/groups/group-002692-70331273f5bb_research.md`

## `sources/bpf-next/drivers/net/phy/bcm-cygnus.c`
- Purpose: Broadcom Cygnus/Omega internal PHY driver built on the shared Broadcom PHY library, adding AFE bring-up, EEE/APD policy, downshift handling, resume reinit, and statistics for Omega.
- Important symbols: `bcm_cygnus_afe_config()` programs analog front-end workarounds; `bcm_cygnus_config_init()` enables interrupts, AFE config, EEE, and APD; `bcm_omega_config_init()` applies revision-based 28nm tuning and disables EEE when downshift/wirespeed is enabled; `bcm_omega_phy_priv` stores stat shadows.
- Dependencies/integration: heavily depends on `bcm-phy-lib.h` helpers for interrupt, AFE, downshift, EEE, APD, and stat collection. Two `phy_driver` entries share the file but have different capability mixes.
- Risks/study notes: Cygnus/Omega resume paths intentionally redo configuration because suspend loses analog/setup state. `bcm_cygnus_resume()` ignores the return value of `genphy_resume()`, so PM error propagation there is weaker than elsewhere.
