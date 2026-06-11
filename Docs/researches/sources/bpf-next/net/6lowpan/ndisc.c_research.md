# Research: sources/bpf-next/net/6lowpan/ndisc.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/6lowpan/ndisc.c`
- Purpose: plugs 6LoWPAN-specific Neighbor Discovery behavior into generic IPv6 ND via `lowpan_ndisc_ops`, mainly for IEEE 802.15.4 short-address handling.
- Important symbols: `lowpan_ndisc_parse_options()`, `lowpan_ndisc_update()`, `lowpan_ndisc_opt_addr_space()`, `lowpan_ndisc_fill_addr_option()`, `lowpan_ndisc_prefix_rcv_add_addr()`. All are compiled only under `CONFIG_IEEE802154_6LOWPAN`.
- Dependencies: generic ND helpers from `<net/ndisc.h>`, address configuration from `<net/addrconf.h>`, and internal 6LoWPAN/802.15.4 helpers from `"6lowpan_i.h"`.
- Integration role: parses source/target LL address ND options with 1-unit 802.15.4 short-address length, updates per-neighbour cached short address under neighbour lock, emits ND options for outgoing RS/NS/NA/Redirect, and adds prefix-derived short-address IPv6 addresses on RA processing.
- Risks: the update path intentionally reacts only on `NEIGH_UPDATE_F_OVERRIDE`; comment says this may be questionable. Invalid short-address option lengths are dropped quietly with debug logs. Behavior is no-op for non-802.15.4 link layers.
- Study notes: `nd_802154_opt_array` and `nd_802154_opts_{src,tgt}_lladdr` are the key glue fields in `struct ndisc_options`; address endianness conversion is explicit via `ieee802154_{be16_to_le16,le16_to_be16}`.
