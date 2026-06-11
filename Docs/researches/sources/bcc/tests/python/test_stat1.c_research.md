# Research: sources/bcc/tests/python/test_stat1.c

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_stat1.c`
- Purpose: packet-counting socket filter that aggregates RX/TX counts per normalized IP pair.
- Important symbols/configuration: `struct IPKey`, `struct IPLeaf`, `BPF_HASH(stats, ..., 256)`, `on_packet(struct __sk_buff *skb)`, `lock_xadd` on `rx_pkts/tx_pkts`.
- Dependencies: `<bcc/proto.h>` packet parser helpers and protocol structs.
- Integration role: companion source for `test_stat1.py`; tests map lookup-or-init, packet parsing, VLAN handling, and atomic increments in a socket filter context.
- Risks: only handles IPv4 and a narrow VLAN branch; normalizes direction by comparing `dst`/`src`, which is test-specific logic rather than generic flow tracking.
- Study notes: good minimal example of stateful packet accounting in classic BCC C.
