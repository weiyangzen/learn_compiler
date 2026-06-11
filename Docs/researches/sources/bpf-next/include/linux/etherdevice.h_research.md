# Research: sources/bpf-next/include/linux/etherdevice.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/etherdevice.h`
Core Ethernet helper library header. It declares address acquisition helpers, Ethernet header ops/builders, GRO helpers, allocators like `alloc_etherdev_mqs()`, and a large set of inline MAC utilities: validation, multicast/broadcast/local tests, random generation, address copy/compare, u64 conversion, per-device address membership, packet type classification, and skb padding/pull helpers. Dependencies are netdevice, skb, random, CRC, endian/unaligned-access assumptions, and architecture word-size traits. Integration is everywhere in Ethernet drivers and common networking code. Risks are alignment-sensitive fast paths (many helpers require `u16` alignment), endian-specific bit tests, and subtle semantics around generated/random vs assigned addresses.
