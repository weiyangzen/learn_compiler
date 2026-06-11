# Research: sources/bpf-next/net/nfc/nci/data.c

Source group: `group-004119-c226849b3474`
Grouped report: `Docs/researches/groups/group-004119-c226849b3474_research.md`

## `sources/bpf-next/net/nfc/nci/data.c`
- Purpose: NCI data-plane fragmentation, TX queueing, RX reassembly, and completion of data exchanges.
- Important symbols: `nci_data_exchange_complete`; `nci_push_data_hdr`; `nci_conn_max_data_pkt_payload_size`; `nci_send_data`; fragment helper `nci_queue_tx_data_frags`; RX reassembly `nci_add_rx_data_frag`; `nci_rx_data_packet`.
- Dependencies: depends on per-connection info (`conn_info` credit/payload limits/callbacks), `ndev->tx_q`, `tx_work`, `data_timer`, and NFC target mode callbacks.
- Integration role: sits below high-level transceive/loopback logic and above raw frame send/receive, enforcing NCI data header formatting and fragmentation semantics.
- Risks: fragmentation copies payload into new SKBs instead of sharing data; RX reassembly uses one device-global partial buffer `rx_data_reassembly`, so correctness depends on serialized incoming fragments per active connection; some protocols strip a trailing status byte from frame-interface payloads.
- Study notes: compare `nci_send_data()` with `nci_tx_work()` in `core.c`; queueing and actual transmit/credit consumption are intentionally split.
