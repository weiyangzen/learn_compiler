# Research: sources/bpf-next/include/net/6lowpan.h

Source group: `group-003829-344f80096a55`
Grouped report: `Docs/researches/groups/group-003829-344f80096a55_research.md`

## `sources/bpf-next/include/net/6lowpan.h`
- Purpose: core internal definitions for 6LoWPAN header compression/decompression, context tables, and IEEE 802.15.4-specific device/private helpers.
- Important symbols: dispatch constants (`LOWPAN_DISPATCH_IPV6`, `LOWPAN_DISPATCH_IPHC`), context structs (`lowpan_iphc_ctx`, `lowpan_iphc_ctx_table`), device-private structs (`lowpan_dev`, `lowpan_802154_dev`, `lowpan_802154_cb`), EUI-48/EUI-64 uncompression helpers, and top-level `lowpan_header_compress()`/`decompress()`.
- Dependencies: IPv6 stack, net namespaces, `mac802154`, debugfs, and skb manipulation helpers.
- Integration role: underpins 6LoWPAN netdevices by managing IPHC contexts and translating between compressed over-the-air frames and normal IPv6 packets.
- Risks: packet parsing helpers like `lowpan_fetch_skb()` are intentionally low-level; callers must honor return semantics and skb pull behavior. Header size macros encode worst-case compression growth and are easy to misuse if headroom assumptions are wrong.
- Study notes: the context table and EUI-based address reconstruction helpers are key to understanding stateless/stateful compression logic. Debug dump helpers exist only under `DEBUG`.
