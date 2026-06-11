# Research: sources/bpf-next/net/6lowpan/iphc.c

Source group: `group-004023-c8b4e7d6235a`
Grouped report: `Docs/researches/groups/group-004023-c8b4e7d6235a_research.md`

## `sources/bpf-next/net/6lowpan/iphc.c`
- Purpose: IPv6 header compression/decompression for 6LoWPAN IPHC, including stateless/stateful unicast compression, multicast compression, traffic-class/flow-label encoding, and delegated next-header compression via NHC helpers.
- Integration: depends on device lltype, link-layer source/destination addresses, and per-device IPHC context tables. Main entry points are `lowpan_header_decompress()` and `lowpan_header_compress()`, which manipulate `skb` data in place and call `lowpan_nhc_*()` for next-header handling.
- Risks/study notes: parsing is branch-heavy and sensitive to malformed/truncated skb data; context lookup is copied under lock for compression and held under lock for decompression; visible bug/risk: `lowpan_is_linklocal_zero_padded(a)` ignores its parameter and references `hdr` directly, making it macro-context-dependent and easy to misuse.
