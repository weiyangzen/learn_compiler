# Research: sources/bpf-next/net/netfilter/nf_conntrack_h323_asn1.c

Source group: `group-004107-542d3fa1039b`
Grouped report: `Docs/researches/groups/group-004107-542d3fa1039b_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_h323_asn1.c`
- Purpose: embedded BER/PER decoder used by H.323 conntrack/NAT helpers to parse RAS, Q.931, and multimedia control messages.
- Important symbols/configuration: custom `field_t` schema drives generic decoders in `Decoders[]`; bitstream state is `struct bitstr`; public entry points are `DecodeRasMessage`, `DecodeMultimediaSystemControlMessage`, and `DecodeQ931`; H.323 type layouts are included from generated `nf_conntrack_h323_types.c`.
- Dependencies/integration/risk/study notes: self-contained parsing layer with only schema include dependency, designed for kernel use and optional trace logging. Risks are manual boundary/accounting logic in bit parsing, heavy reliance on encoded schema correctness, and minimal error recovery once bounds/range checks fail. Study `decode_seq` and `decode_choice` first; most higher-level decoders are small wrappers around those primitives.
