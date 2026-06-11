# Research: sources/bpf-next/drivers/ufs/host/tc-dwc-g210-pltfrm.c

Source group: `group-003395-2cd3d8dfa68f`
Grouped report: `Docs/researches/groups/group-003395-2cd3d8dfa68f_research.md`

## `sources/bpf-next/drivers/ufs/host/tc-dwc-g210-pltfrm.c`
- Purpose: OF/platform equivalent of the G210 test-chip driver.
- Important symbols: two static `ufs_hba_variant_ops` select either `tc_dwc_g210_config_20_bit` or `_40_bit`; DT compatibles are `snps,g210-tc-6.00-20bit` and `snps,g210-tc-6.00-40bit`.
- Dependencies: uses `ufshcd_pltfrm_init()`/`ufshcd_pltfrm_remove()`, shared DWC link-startup notify, and standard platform PM helpers.
- Integration role: DT match data picks the PHY init recipe, then generic UFS platform initialization owns the controller lifecycle.
- Risks: probe assumes `of_match_node()` succeeds and casts away const on `.data`; behavior is entirely DT-driven, so wrong compatible means wrong PHY programming.
- Study notes: compared with the PCI glue, the type selection is static in DT rather than runtime via module parameter.
