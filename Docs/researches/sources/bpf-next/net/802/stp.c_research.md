# Research: sources/bpf-next/net/802/stp.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/802/stp.c`
- Purpose: SAP-level demultiplexer for STP and GARP traffic received over LLC BPDU SAP.
- Important symbols: `stp_pdu_rcv()`, `stp_proto_register()`, `stp_proto_unregister()`, `garp_protos[]`, `stp_proto`, `sap_registered`.
- Dependencies: LLC SAP open/close APIs, `struct stp_proto` ABI, Ethernet address helpers, RCU.
- Integration role: opens the BPDU SAP lazily on first protocol registration, routes multicast destinations `01:80:c2:00:00:20-2f` to per-address GARP consumers, and all others to the single STP consumer.
- Risks: only one non-GARP STP consumer exists globally. GARP slot selection uses the last MAC byte and assumes the reserved range. Incorrect group address registration could index wrong slot.
- Study notes: receive handler validates LLC SSAP/DSAP/control before dispatching.
