# Research: sources/bpf-next/drivers/net/ethernet/ti/cpsw.h

Source group: `group-002666-ff34af773877`
Grouped report: `Docs/researches/groups/group-002666-ff34af773877_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw.h`
- Small shared header with MAC packing helpers and external hooks for PHY-mode selection and SoC MAC address retrieval.
- Important symbols: `mac_hi`, `mac_lo`, `cpsw_phy_sel()` with a `CONFIG_TI_CPSW_PHY_SEL` stub fallback, and `ti_cm_get_macid()`.
- Integration/risk notes: this header is intentionally thin; most behavior lives in `cpsw_priv*` and driver files. The `cpsw_phy_sel` stub means call sites must tolerate it being a no-op when the config is disabled.
