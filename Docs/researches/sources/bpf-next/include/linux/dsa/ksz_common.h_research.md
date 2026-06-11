# Research: sources/bpf-next/include/linux/dsa/ksz_common.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/dsa/ksz_common.h`
Common helpers and tagger-side metadata for Microchip KSZ DSA drivers. Important pieces are timestamp decode masks plus `ksz_decode_tstamp()`, deferred transmit work struct, tagger callback table, and a `skb->cb` overlay `struct ksz_skb_cb`. Dependencies include DSA, `ktime`, skbuff, and kthread work; integration role is to standardize timestamp handling and per-packet private data across KSZ taggers. Risks/study notes: the timestamp format is nonstandard 2-bit-seconds/30-bit-nanoseconds, and `skb->cb` overlays are fragile ABI between producer and consumer paths.
