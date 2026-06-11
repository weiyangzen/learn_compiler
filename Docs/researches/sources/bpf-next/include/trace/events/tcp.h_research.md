# Research: sources/bpf-next/include/trace/events/tcp.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/events/tcp.h`
- Purpose: declares the TCP tracepoint set, covering retransmits, resets, socket lifecycle, receive-buffer growth, SYNACK retransmit, sendmsg batching, probes, checksum failures, congestion state, hash/authentication failures, and TCP-AO diagnostics.
- Important symbols/config: heavy use of `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, and `DEFINE_EVENT`; address capture is centralized through `TP_STORE_ADDRS`, `TP_STORE_ADDR_PORTS`, and `TP_STORE_ADDR_PORTS_SKB`; `DEFINE_RST_REASON` exports `sk_rst_reason` values for user-space decoders; `CONFIG_TCP_AO` gates AO-specific events.
- Dependencies/integration: depends on core TCP/IPv4/IPv6 socket structs and `trace/events/net_probe_common.h`; emitted data is tuned for ftrace/perf/BPF consumers with both printable strings and filterable scalar fields.
- Risks/study notes: many events assume valid `sk`/`skb` layout and sometimes nullable inputs (`tcp_send_reset`); address-family handling is mixed IPv4/IPv6 and worth checking via the helper macros rather than per-event code; this file is a good map of which TCP internals the kernel considers operationally observable.
