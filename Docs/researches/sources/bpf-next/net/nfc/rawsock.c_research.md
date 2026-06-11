# Research: sources/bpf-next/net/nfc/rawsock.c

Source group: `group-004120-60c7cdacd92e`
Grouped report: `Docs/researches/groups/group-004120-60c7cdacd92e_research.md`

## `sources/bpf-next/net/nfc/rawsock.c`
Purpose: NFC raw/seqpacket socket implementation for direct target activation, data exchange, and passive packet observation. Important symbols: `rawsock_create()`, `rawsock_connect()`, `rawsock_sendmsg()/recvmsg()`, async TX worker `rawsock_tx_work`, completion callback `rawsock_data_exchange_complete()`, and broadcast helper `nfc_send_to_raw_sock()`. Dependencies/integration: uses `nfc_get_device()`, `nfc_activate_target()`, `nfc_data_exchange()`, and `nfc_deactivate_target()` from the core; `SOCK_RAW` sockets are receive-only taps linked in `raw_sk_list`, while `SOCK_SEQPACKET` sockets actively drive exchanges. Risks/study notes: release/destruct ordering is defensive against worker/device lifetime races; TX queue state is protected by `sk_write_queue.lock`; connect validates `target_idx` against the device’s rolling target index window, which is easy to miss when tracing attach failures.
