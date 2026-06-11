# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/htc.h

Source group: `group-002733-c62f790a6ee1`
Grouped report: `Docs/researches/groups/group-002733-c62f790a6ee1_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/htc.h`
- **Purpose:** HTC wire-format and state-definition header. It defines message IDs, header bitfields, service IDs, endpoint IDs, trailer record formats, connection response structures, and the in-memory endpoint/HTC controller objects.
- **Important symbols/config:** `ath11k_htc_hdr` is the per-packet transport header; `ath11k_htc_msg_id`, `ath11k_htc_svc_id`, and `ath11k_htc_ep_id` define the protocol namespace. Runtime structs are `ath11k_htc_ep`, `ath11k_htc_svc_conn_req/resp`, `ath11k_htc_svc_tx_credits`, and `ath11k_htc`, which holds endpoint table, control response buffer/completion, credit tables, and target credit size.
- **Dependencies/integration:** Uses kernel types, sk_buff, timers, and `struct ath11k_base`. The definitions here are consumed directly by `htc.c` and indirectly by WMI/HTT users registering endpoint callbacks.
- **Risks/study notes:** This is another ABI boundary: message/flag fields must match firmware exactly. Credit-flow behavior is split between protocol flags here and policy in `htc.c`. For study, focus first on `ath11k_htc_hdr`, service/endpoint enums, and `ath11k_htc` runtime state; the remaining structs are mostly handshake/trailer payloads around those core concepts.
