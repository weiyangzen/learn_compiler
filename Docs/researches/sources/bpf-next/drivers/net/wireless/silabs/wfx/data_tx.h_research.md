# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/data_tx.h

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/data_tx.h`
- Purpose: TX-path type declarations shared across queueing, BH, and confirmation handling.
- Important symbols: `struct wfx_tx_policy`, `struct wfx_tx_policy_cache`, `struct wfx_tx_priv`, and prototypes for TX submission/flush plus skb helpers.
- Integration/risk/study notes: exposes that retry policies are cached by firmware policy slot index (`HIF_TX_RETRY_POLICY_MAX`) and that per-skb driver-private space stores `xmit_timestamp`, `icv_size`, `vif_id`. Misuse of these helpers would corrupt status or pending-queue handling.
