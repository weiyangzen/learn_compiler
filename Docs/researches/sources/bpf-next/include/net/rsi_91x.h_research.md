# Research: sources/bpf-next/include/net/rsi_91x.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/rsi_91x.h`
- Purpose: interface header for Redpine/RSI 91x coexistence/module interaction.
- Important symbols: HAL queue IDs, `enum rsi_coex_queues`, `enum rsi_host_intf`, `struct rsi_proto_ops`, `struct rsi_mod_ops`, and extern `rsi_bt_ops`.
- Dependencies: skbuff.
- Integration role: defines the callback contract between a transport/protocol layer and pluggable modules such as Bluetooth coexistence support.
- Risks/study notes: queue numbers are hard-coded and likely firmware/transport ABI; `recv_pkt` consumes raw message bytes rather than skb, unlike send path.
