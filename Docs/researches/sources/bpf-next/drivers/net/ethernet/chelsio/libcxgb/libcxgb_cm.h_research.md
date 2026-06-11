# Research: sources/bpf-next/drivers/net/ethernet/chelsio/libcxgb/libcxgb_cm.h

Source group: `group-002440-9d680bc1e50f`
Grouped report: `Docs/researches/groups/group-002440-9d680bc1e50f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/libcxgb/libcxgb_cm.h`
- Purpose: declarations and inline builders for common Chelsio CPL helpers.
- Important symbols: route/tuple APIs, `cxgb_is_neg_adv()`, MTU/window helpers (`cxgb_best_mtu()`, `cxgb_compute_wscale()`), and a set of skb constructors for `CPL_TID_RELEASE`, `CPL_CLOSE_CON_REQ`, `CPL_ABORT_REQ/RPL`, and `CPL_RX_DATA_ACK`.
- Dependencies: CXGB4, CPL message layouts, `l2t`, and Linux TCP/IP structs.
- Integration role: provides small reusable primitives for higher-level Chelsio modules to construct control-plane messages with consistent formatting.
- Risks: the inline skb constructors assume the caller provided enough tailroom and the expected zeroed/empty skb state; misuse will silently corrupt packet layout.
- Study notes: this header is mostly thin wrappers around `INIT_TP_WR`, `OPCODE_TID`, and `set_wr_txq`.
