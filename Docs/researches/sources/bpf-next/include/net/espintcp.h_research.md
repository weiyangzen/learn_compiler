# Research: sources/bpf-next/include/net/espintcp.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/espintcp.h`
Purpose: state and APIs for ESP-in-TCP ULP handling. Important symbols: `espintcp_init()`, queue/push helpers, `tcp_is_ulp_esp()`, `struct espintcp_msg`, and `struct espintcp_ctx` with `strparser`, skb queues, partial-message state, saved socket callbacks, work item, and `tx_running`. Dependencies/integration: plugs IPsec/ESP onto TCP ULP infrastructure and sk_msg/strparser facilities. Risks/study notes: callback replacement/restoration and queued partial-message handling are concurrency-sensitive; `espintcp_getctx()` reads `icsk_ulp_data` directly and relies on external lifetime guarantees except for diag.
