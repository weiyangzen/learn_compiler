# Research: sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_trace.h

Source group: `group-002459-505e13fe63e6`
Grouped report: `Docs/researches/groups/group-002459-505e13fe63e6_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_trace.h`
Purpose: tracepoint definitions for `funeth` TX and RX datapath observability.

Important symbols/configuration:
- `TRACE_SYSTEM funeth`
- Events:
  - `TRACE_EVENT(funeth_tx, ...)`
  - `TRACE_EVENT(funeth_tx_free, ...)`
  - `TRACE_EVENT(funeth_rx, ...)`
- Uses `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE funeth_trace`.

Dependencies:
- Linux tracepoint infrastructure.
- `funeth_txrx.h` for queue structure fields used in trace payloads.

Integration role:
- Included with `CREATE_TRACE_POINTS` in RX/TX implementation to emit datapath events.
- Captures queue id, descriptor indices, lengths, gather list counts, hash/classification fields.

Risks:
- Trace payloads reference live queue fields; changes to queue struct layout or semantics should preserve trace usefulness.
- Tracepoint inclusion pattern depends on exactly one compilation unit defining `CREATE_TRACE_POINTS`.

Study notes:
- The TX free trace is particularly useful for matching enqueue/reclaim behavior.
- RX trace exposes `cls_vec` and hash, which helps correlate hardware parsing to stack-visible metadata.
