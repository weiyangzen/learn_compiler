# Research: sources/bpf-next/net/6lowpan/nhc.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/6lowpan/nhc.c`
- Purpose: registry and dispatcher for 6LoWPAN next-header compression (NHC) modules.
- Important symbols: global table `lowpan_nexthdr_nhcs[NEXTHDR_MAX + 1]`, spinlock `lowpan_nhc_lock`, lookup helper `lowpan_nhc_by_nhcid()`, public APIs `lowpan_nhc_check_compression()`, `lowpan_nhc_do_compression()`, `lowpan_nhc_do_uncompression()`, `lowpan_nhc_add()`, `lowpan_nhc_del()`.
- Dependencies: IPv6 next-header values, `sk_buff` mutation helpers, and `struct lowpan_nhc` definition from `nhc.h`.
- Integration role: outbound path indexes NHC handlers by IPv6 `hdr->nexthdr`; inbound path scans registered handlers by NHC ID/mask match on the compressed packet byte stream.
- Risks: comment documents a race window around module unload between compression check and actual compression; current mitigation is to fail the packet. Registry allows only one handler per `nexthdr`, so RFC6282 and RFC7400 variants cannot coexist for the same protocol in this table.
- Study notes: uncompression restores `hdr->nexthdr` and resets `skb` transport header; `synchronize_net()` after delete ensures readers are drained before module memory can vanish.
