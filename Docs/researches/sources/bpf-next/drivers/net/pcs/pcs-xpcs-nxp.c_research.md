# Research: sources/bpf-next/drivers/net/pcs/pcs-xpcs-nxp.c

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/pcs/pcs-xpcs-nxp.c`
**Purpose:** NXP-specific PMA tuning helpers layered onto Synopsys DW XPCS. **Important symbols/config:** `nxp_sja1105_sgmii_pma_config()` flips TX polarity; `nxp_sja1110_pma_config()` writes a fixed sequence of PMA/PLL/trim/equalizer registers; exported wrappers select SGMII vs 2500BASE-X parameter sets. **Dependencies/integration:** called through `pma_config` hooks from `pcs-xpcs.c` compat tables. **Risks/study notes:** these are magic-value-heavy hardware init sequences; correctness is entirely hardware-specific and fragile to undocumented revisions.
