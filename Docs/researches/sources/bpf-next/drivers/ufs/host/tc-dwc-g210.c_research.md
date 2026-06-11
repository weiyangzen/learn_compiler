# Research: sources/bpf-next/drivers/ufs/host/tc-dwc-g210.c

Source group: `group-003395-2cd3d8dfa68f`
Grouped report: `Docs/researches/groups/group-003395-2cd3d8dfa68f_research.md`

## `sources/bpf-next/drivers/ufs/host/tc-dwc-g210.c`
- Purpose: shared Synopsys G210 PHY/RMMI programming routines used by both PCI and platform glue.
- Important symbols: `tc_dwc_g210_setup_40bit_rmmi()`, `tc_dwc_g210_setup_20bit_rmmi_lane0()`, `_lane1()`, and `_20bit_rmmi()` build tables of `ufshcd_dme_attr_val`; exported entry points are `tc_dwc_g210_config_40_bit()` and `_20_bit()`.
- Dependencies: relies on DWC-specific helper `ufshcd_dwc_dme_set_attrs()`, UIC attribute macros from UniPro/DWC headers, and lane-count reads via `PA_AVAILRXDATALANES` / `PA_AVAILTXDATALANES`.
- Integration role: encapsulates vendor PHY programming so bus-specific drivers only choose which exported routine to invoke as `phy_initialization`.
- Risks: large literal attribute tables are hard to audit and easy to drift from hardware requirements; duplicate writes exist (`CFGRXCDR8`, `CFGRXOVR6` in 40-bit setup); DME failures short-circuit but higher-level callers only log generic “Configuration failed”.
- Study notes: this is ABI-relevant low-level tuning code; lane1 setup is conditional on negotiated 2-lane topology.
