# Research: sources/bpf-next/include/linux/netfilter/nf_conntrack_h323_asn1.h

Source group: `group-003791-d4683f621208`
Grouped report: `Docs/researches/groups/group-003791-d4683f621208_research.md`

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_h323_asn1.h`
Declaration header for the specialized minimal ASN.1 decoder used by H.323 conntrack/NAT code.

- Important symbols: `Q931` wrapper type, decode result codes `H323_ERROR_*`, and decoder entrypoints `DecodeRasMessage()`, `DecodeQ931()`, `DecodeMultimediaSystemControlMessage()`.
- Dependencies: kernel types and generated H.323 type definitions from `nf_conntrack_h323_types.h`.
- Integration role: isolates parsing of BER/PER-encoded H.323 control traffic into a small, allocation-free decoder surface the conntrack helper can use.
- Risks: comments document hard limits: only IPv4 addresses, fixed faststart bounds, and packet-size assumptions around fragmentation. Those constraints matter when judging protocol coverage.
- Study notes: the long comment is valuable: this parser is intentionally incomplete and optimized for helper needs, not general ASN.1 correctness.
