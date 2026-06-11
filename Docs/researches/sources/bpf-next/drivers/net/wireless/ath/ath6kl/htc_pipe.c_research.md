# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/htc_pipe.c

Source group: `group-002750-4ed49cbbe3e3`
Grouped report: `Docs/researches/groups/group-002750-4ed49cbbe3e3_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/htc_pipe.c`
- Purpose: pipe-mode HTC implementation, used for transports that pass `sk_buff`s through HIF instead of mailbox reads/writes.
- Important symbols/configuration: TX queue drain path (`htc_try_send`, `htc_issue_packets`), control-packet allocation/handshake, pipe credit assignment (`htc_setup_target_buffer_assignments`), TX completion lookup (`htc_lookup_tx_packet`), RX completion path `ath6kl_htc_pipe_rx_complete`, and endpoint reset/flush helpers.
- Dependencies: `core.h`, `debug.h`, `hif-ops.h`; it depends on HIF pipe send/default/map/free-queue APIs and shares HTC message structs from `htc.h`.
- Integration role: alternative HTC backend selected via `ath6kl_htc_pipe_attach()`. It reuses the generic `htc_target`/`htc_endpoint` model but maps traffic onto UL/DL pipes and `sk_buff`-based completions instead of mailbox fetch loops.
- ABI/protocol-relevant details: still prepends/parses the same packed HTC frame header; control responses are copied into a fixed local buffer; credit reports are parsed only from trailers, not via mailbox lookahead machinery.
- Risks: TX completion depends on matching completed `skb` objects against a lookup queue; control-response handling uses polling and a single shared response buffer; several paths are TODO/minimal compared with mailbox mode (`activity_changed`, `credit_setup`, `htc_config_target_hif_pipe`).
- Study notes: compare this file directly against `htc_mbox.c` to see which behaviors are transport-generic versus mailbox-specific. The major conceptual difference is that HIF owns packet movement here, while mailbox mode explicitly fetches frames and bundles.
