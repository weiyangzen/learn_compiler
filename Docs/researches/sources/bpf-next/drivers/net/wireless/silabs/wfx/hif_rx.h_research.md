# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/hif_rx.h

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/hif_rx.h`
- Purpose: declaration header for HIF RX dispatch.
- Important symbols: `wfx_handle_rx()`.
- Integration/risk/study notes: minimal header; the important context is that BH owns skb lifetime until it reaches this API.
