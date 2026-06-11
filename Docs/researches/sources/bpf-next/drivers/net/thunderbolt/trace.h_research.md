# Research: sources/bpf-next/drivers/net/thunderbolt/trace.h

Source group: `group-002705-efee8c7a819d`
Grouped report: `Docs/researches/groups/group-002705-efee8c7a819d_research.md`

## `sources/bpf-next/drivers/net/thunderbolt/trace.h`
Purpose: tracepoint definitions for frame allocation/free, frame-level RX/TX events, and skb lifecycle events in the Thunderbolt networking driver.

- Important symbols: event classes `tbnet_frame`, `tbnet_ip_frame`, `tbnet_skb`; concrete events like `tbnet_alloc_rx_frame`, `tbnet_invalid_rx_ip_frame`, `tbnet_tx_skb`, `tbnet_consume_skb`.
- Dependencies: tracepoint infrastructure, DMA direction enums, `struct sk_buff`.
- Integration role: instrumentation hooks used throughout `main.c` to observe DMA buffer lifecycle and protocol framing behavior.
- Risks: tracepoints expose pointer values and physical DMA addresses to tracing consumers, which is typical kernel tracing behavior but sensitive in some environments.
- Study notes: `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` explain the Makefile include-path tweak; the event payloads are compact and map closely to critical driver state transitions.
