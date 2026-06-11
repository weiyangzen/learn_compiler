# Research: sources/bpf-next/net/nfc/digital_dep.c

Source group: `group-004118-95e2571b4dd5`
Grouped report: `Docs/researches/groups/group-004118-95e2571b4dd5_research.md`

## `sources/bpf-next/net/nfc/digital_dep.c`
Implements NFC-DEP initiator/target activation and data exchange, including ATR/PSL/DEP PDUs, chaining, ACK/NACK/ATN/RTOX handling, CRC/SOD framing, and payload-size negotiation. This is the most protocol-dense part of the digital stack.

Important symbols: packed PDU structs (`digital_atr_req/res`, `digital_psl_req/res`, `digital_dep_req_res`), payload-size maps, response-wait-time map, SOD helpers, `digital_in_send_atr_req()`, `digital_in_send_dep_req()`, `digital_tg_send_dep_res()`, and the large receive state machines `digital_in_recv_dep_res()` / `digital_tg_recv_dep_req()`. Mutable session state lives in `ddev` fields such as `curr_nfc_dep_pni`, `dep_rwt`, `local_payload_max`, `remote_payload_max`, `saved_skb`, and `chaining_skb`.

Dependencies/integration: builds on `digital_core.c` command submission and NFC core events like `nfc_dep_link_is_up()` / `nfc_tm_activated()` / `nfc_tm_data_received()`. It also uses local/general bytes hooks from the NFC core for ATR exchange.

Risks/study notes: retry logic is subtle and asymmetric between initiator and target, especially around timeout vs CRC failure and re-sending `saved_skb`. Chaining, PNI advancement, and DID/NAD rejection rules are easy sources of protocol regressions.
