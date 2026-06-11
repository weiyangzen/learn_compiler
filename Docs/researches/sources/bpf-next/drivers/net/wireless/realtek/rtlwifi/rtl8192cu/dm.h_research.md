# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/dm.h

Source group: `group-002866-02f67e2ff8ed`
Grouped report: `Docs/researches/groups/group-002866-02f67e2ff8ed_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/dm.h`
- Purpose: CU DM declarations layered on top of CE DM definitions.
- Important symbols: export of `rtl92cu_dm_dynamic_txpower()` plus power-index save/write/restore helpers.
- Dependencies: includes `../rtl8192ce/dm.h`.
- Integration role: thin interface between CU runtime DM policy and lower-level TX power programming.
- Risks: implementation of `dm_savepowerindex()/dm_writepowerindex()/dm_restorepowerindex()` is not visible here, so their side effects must be traced elsewhere.
- Study notes: this header is mostly a bridge, not a policy definition.
