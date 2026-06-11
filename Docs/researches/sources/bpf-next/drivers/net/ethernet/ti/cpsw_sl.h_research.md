# Research: sources/bpf-next/drivers/net/ethernet/ti/cpsw_sl.h

Source group: `group-002666-ff34af773877`
Grouped report: `Docs/researches/groups/group-002666-ff34af773877_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw_sl.h`
- Public interface for sliver accessors and MACCONTROL feature bits.
- Important symbols: `enum cpsw_sl_regs`, the `CPSW_SL_CTL_*` bit definitions, and the basic sliver API (`cpsw_sl_get`, reset, ctl set/clear, idle wait, raw reg read/write).
- Integration/risk notes: feature bits are the contract used by link-adjust and timestamp setup code in the higher layers. If a bit is not in a matched device’s `control_features`, `cpsw_sl_ctl_set/clr` will reject it.
