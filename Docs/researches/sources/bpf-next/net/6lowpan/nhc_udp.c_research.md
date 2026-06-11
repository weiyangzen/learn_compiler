# Research: sources/bpf-next/net/6lowpan/nhc_udp.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/6lowpan/nhc_udp.c`
- Purpose: full RFC6282 UDP next-header compression and uncompression implementation.
- Important symbols: port-compression constants, `udp_uncompress()`, `udp_compress()`, `LOWPAN_NHC(nhc_udp, ..., sizeof(struct udphdr), ...)`.
- Dependencies: `nhc.h`, generic 6LoWPAN helpers like `lowpan_fetch_skb()`, `lowpan_push_hc_data()`, and per-link metadata via `lowpan_dev()` / `lowpan_802154_cb()`.
- Integration role: handles all four RFC6282 UDP port-compression modes, always carries checksum inline, reconstructs UDP length from frame context on decompression.
- Risks: checksum-elision bit is explicitly unsupported and treated as failure; `BUG()` guards supposedly unreachable port-mode decoding. Length inference depends on link-layer metadata and `skb->len`, so malformed lower-layer size bookkeeping can corrupt semantics.
- Study notes: `nexthdrlen = sizeof(struct udphdr)` is what allows `nhc.c` to skip the original transport header after compression.
