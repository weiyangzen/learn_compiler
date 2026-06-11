# Research: sources/bcc/src/cc/export/proto.h

Source group: `group-000073-8fa11a25c3da`
Grouped report: `Docs/researches/groups/group-000073-8fa11a25c3da_research.md`

## `sources/bcc/src/cc/export/proto.h`
Purpose: defines packed packet header structs used by classic BCC “packet” syntax (`ethernet_t`, `ip_t`, `tcp_t`, `vxlan_t`, etc.). Key configuration is `BPF_PACKET_HEADER`, which marks these structs as `packed` and `deprecated("packet")`; the deprecation tag is intentionally reused by the frontend rewriter to identify packet-header field accesses. Dependencies are minimal: `uapi/linux/if_ether.h` and compiler bitfield layout. Integration role: `BTypeVisitor` rewrites reads/writes of fields from pointers to these types into `bpf_dext_pkt`/`bpf_dins_pkt` calls instead of direct memory access. Risk: bitfield layout and endianness are compiler-sensitive, so correctness depends on the rewrite intercepting accesses rather than generated C layout being used literally.
