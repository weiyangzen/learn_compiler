# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/data_tx.c

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/data_tx.c`
- Purpose: transmit-path implementation from mac80211 skb to firmware HIF TX request, including retry policy caching, queueing, and TX confirmation post-processing.
- Important symbols: retry-policy machinery (`wfx_tx_policy_*`), `wfx_tx()`, `wfx_tx_inner()`, `wfx_skb_tx_priv()`, `wfx_tx_confirm_cb()`, and `wfx_flush()`. Depends on `queue.c`, `hif_api_cmd.h`, `hif_tx_mib.h`, mac80211 rate control, and firmware buffer accounting in BH.
- Integration/risk/study notes: this is a dense correctness hotspot. Risks include rate-fixup assumptions, headroom/alignment dependence, packet ID overloading, policy-cache exhaustion stopping all queues, and subtle cleanup ordering between pending queues and TX status reporting. Study with `data_tx.h`, `queue.c`, `hif_tx.c`, and HIF TX struct definitions.
