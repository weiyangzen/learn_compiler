# Research: sources/bpf-next/include/net/llc_if.h

Source group: `group-003835-4947eb2eac9a`
Grouped report: `Docs/researches/groups/group-003835-4947eb2eac9a_research.md`

## `sources/bpf-next/include/net/llc_if.h`
- Purpose: network-layer-facing LLC primitive definitions and a small API for establishing connections and sending/disconnecting.
- Important symbols: primitive families (`LLC_DATAUNIT_PRIM`, `LLC_CONN_PRIM`, etc.), primitive directions (`LLC_IND`, `LLC_CONFIRM`), primitive types (`REQ`, `IND`, `RESP`, `CONFIRM`), reset/disconnect/status reason codes, and functions `llc_establish_connection`, `llc_build_and_send_pkt`, `llc_send_disc`.
- Dependencies: device/link-layer headers, Linux LLC ABI, Ethernet helpers, and `net/llc.h`.
- Integration role: provides the semantic vocabulary passed through LLC state events and confirmations; higher layers can reason about connect/reset/disconnect outcomes using these constants.
- Risks: status/reason namespaces are numeric and reused across different confirm/indication contexts, so misuse is easy without careful call-site discipline.
- Study notes: this is interface vocabulary rather than behavior. It becomes meaningful when read beside `llc_s_ev.h` and `llc_c_ev.h`, which embed primitive metadata into skb-backed events.
