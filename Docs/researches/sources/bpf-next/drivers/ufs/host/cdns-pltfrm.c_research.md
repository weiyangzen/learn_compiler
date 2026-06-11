# Research: sources/bpf-next/drivers/ufs/host/cdns-pltfrm.c

Source group: `group-003395-2cd3d8dfa68f`
Grouped report: `Docs/researches/groups/group-003395-2cd3d8dfa68f_research.md`

## `sources/bpf-next/drivers/ufs/host/cdns-pltfrm.c`
- Purpose: Cadence platform glue driver that supplies `ufs_hba_variant_ops` around the generic `ufshcd_pltfrm` flow.
- Important symbols: `cdns_ufs_host` stores 12 L4 DME attributes; `cdns_ufs_set_hclkdiv()` programs `CDNS_UFS_REG_HCLKDIV` from `core_clk`; `cdns_ufs_hibern8_notify()` snapshots/restores L4 state across hibern8; `cdns_ufs_m31_16nm_phy_initialization()` tweaks `CDNS_UFS_REG_PHY_XCFGD1`.
- Dependencies: relies on `ufshcd-pltfrm.h`, DME helpers, clock-list naming (`core_clk`), DT compatibles `cdns,ufshc` and `cdns,ufshc-m31-16nm`, and standard ufshcd PM callbacks.
- Integration role: wraps Cadence-specific pre-HCE, pre-link, PHY-init, and hibern8 handling, then delegates probe/remove/PM to the common platform framework.
- Risks: DME get/set return values are ignored when caching/restoring L4 attrs; probe assumes `of_match_node()` succeeds and dereferences `of_id->data`; `core_clk` name mismatch causes hard failure in HCLKDIV setup.
- Study notes: the visible Cadence specialization is mostly timing/state preservation rather than large register programming.
