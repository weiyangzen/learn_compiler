# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/hif_api_cmd.h

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/hif_api_cmd.h`
- Purpose: firmware command/confirmation/indication ABI for operational WLAN actions: scan, join, TX, keys, PM, EDCA, beaconing, link mapping, and RX indications.
- Important symbols: `enum wfx_hif_requests_ids`, `enum wfx_hif_confirmations_ids`, `enum wfx_hif_indications_ids`, `struct wfx_hif_req_tx/cnf_tx`, `struct wfx_hif_ind_rx`, scan/join/PM/key structs, queue/frame-format enums, and `HIF_LINK_ID_*`.
- Integration/risk/study notes: this is the primary on-wire firmware contract consumed by `hif_tx.c`, `hif_rx.c`, `data_tx.c`, and `data_rx.c`. Risks are packed-bitfield layout and version drift; many fields are not validated beyond basic WARNs. Read as the protocol spec for the rest of the `wfx` code.
