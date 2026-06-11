# Research: sources/bpf-next/net/nfc/hci/hcp.c

Source group: `group-004119-c226849b3474`
Grouped report: `Docs/researches/groups/group-004119-c226849b3474_research.md`

## `sources/bpf-next/net/nfc/hci/hcp.c`
- Purpose: HCP packetization/depacketization layer for HCI commands, events, and responses.
- Important symbols: `nfc_hci_hcp_message_tx()` fragments one HCP message into one or more packet SKBs; `nfc_hci_hcp_message_rx()` dispatches by HCP type.
- Dependencies: uses `struct hci_msg`, `hdev->max_data_link_payload`, `msg_tx_queue`, `msg_tx_work`, and the HCP constants/macros from `hci.h`.
- Integration role: sits between high-level HCI command helpers and the LLC transport queue; this is where payloads become packet fragments suitable for lower link layers.
- Risks: fragmentation logic reuses the first payload byte position for the HCP header and later fragments treat the first byte as continued data; correctness depends on careful `ptr`/`data_link_len` arithmetic. The last-fragment marker is set with `packet->header |= ~NFC_HCI_FRAGMENT`, which is compact but non-obvious.
- Study notes: compare TX fragmentation here with RX reassembly in `core.c` to understand the full HCP framing model.
