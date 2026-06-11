# Research: sources/bpf-next/include/trace/events/sunvnet.h

Source group: `group-003859-89e195dde62e`
Grouped report: `Docs/researches/groups/group-003859-89e195dde62e_research.md`

## `sources/bpf-next/include/trace/events/sunvnet.h`
- Purpose: traces Sun virtual network receive/ack/trigger activity with small integer state payloads.
- Important symbols/configuration: `vnet_rx_one`, `vnet_rx_stopped_ack`, `vnet_tx_trigger`, `vnet_skip_tx_trigger`, plus a shared `vnet_tx_stopped_ack_template` used for three transmit-side stopped-ack variants.
- Dependencies/integration/risk/study notes: depends only on generic tracepoint support in this header, so higher-level semantics live entirely in emitters elsewhere. Visible issue: the closing comment says `_TRACE_SOCK_H`, which is only a comment mismatch.
