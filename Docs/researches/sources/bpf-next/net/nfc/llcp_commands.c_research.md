# Research: sources/bpf-next/net/nfc/llcp_commands.c

Source group: `group-004119-c226849b3474`
Grouped report: `Docs/researches/groups/group-004119-c226849b3474_research.md`

## `sources/bpf-next/net/nfc/llcp_commands.c`
- Purpose: LLCP PDU/TLV construction, TLV parsing, and enqueueing of outbound control/data PDUs.
- Important symbols: TLV parsers/builders (`nfc_llcp_build_tlv`, `nfc_llcp_parse_gb_tlv`, `nfc_llcp_parse_connection_tlv`); SDP TLV builders/frees; header helpers `llcp_add_header`/`llcp_allocate_pdu`; outbound send helpers for `CONNECT`, `CC`, `SNL`, `DM`, `DISC`, `I`, `UI`, and `RR`.
- Dependencies: consumes LLCP constants and `nfc_llcp_local` / `nfc_llcp_sock` state, queues SKBs onto `local->tx_queue`, and uses NFC core send-SKB allocators.
- Integration role: acts as the serialization layer beneath socket/core logic; higher-level LLCP code decides what to send, this file builds the bytes and queues them.
- Risks: TLV parsing trusts the outer loop length accounting but does not reject duplicate/unknown TLVs beyond logging; send path fragments I/UI payloads against negotiated MIU but stores full message copies in heap buffers first; SDP request timeout handling depends on timers managed in `llcp_core.c`.
- Study notes: `nfc_llcp_send_connect()` and `nfc_llcp_send_i_frame()` are the best examples of control-PDU vs data-PDU construction.
