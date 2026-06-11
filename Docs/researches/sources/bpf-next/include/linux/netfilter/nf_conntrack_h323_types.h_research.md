# Research: sources/bpf-next/include/linux/netfilter/nf_conntrack_h323_types.h

Source group: `group-003791-d4683f621208`
Grouped report: `Docs/researches/groups/group-003791-d4683f621208_research.md`

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_h323_types.h`
Generated H.323 ASN.1-derived type definitions used by the decoder/helper stack.

- Important symbols: many `typedef struct` models for transport addresses, logical channels, H.225/H.245 messages, `H323_UU_PDU`, `RasMessage`, and related CHOICE/SEQUENCE wrappers with `options` bitfields and `choice` enums.
- Dependencies: none beyond basic C types in this header; it is a generated schema representation.
- Integration role: provides the in-memory parse targets for the decoder declared in `nf_conntrack_h323_asn1.h` and for address/port extraction in the H.323 helper/NAT code.
- Risks: many fields encode presence with manual bit flags and discriminated unions. Consumers must check `choice` and `options` before dereferencing union members. Fixed-size arrays (`item[30]`, `[10]`, `[4]`) reflect parser limits and can truncate protocol expressiveness.
- Study notes: treat this as a generated schema map, not handwritten business logic. The recurring pattern is `options` bitmask for optional SEQUENCE fields and `choice` enum for ASN.1 CHOICE nodes.
