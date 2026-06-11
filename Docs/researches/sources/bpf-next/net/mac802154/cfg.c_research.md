# Research: sources/bpf-next/net/mac802154/cfg.c

Source group: `group-004098-ad649fb99c1d`
Grouped report: `Docs/researches/groups/group-004098-ad649fb99c1d_research.md`

## `sources/bpf-next/net/mac802154/cfg.c`
- Purpose: cfg802154 operation table and implementations for interface management, PHY parameter updates, suspend/resume, scan/beacon control, association/disassociation, and optional LLSEC netlink hooks.
- Important symbols: deprecated and modern iface add/remove wrappers; PM hooks `ieee802154_suspend()` / `ieee802154_resume()`; setters for channel/CCA/ED/tx power/PAN/addresses/backoff/LBT/ACK defaults; scan/beacon entry points; association flow `mac802154_associate()` and disassociation helpers; conditional LLSEC table/CRUD operations under `CONFIG_IEEE802154_NL802154_EXPERIMENTAL`; exported `mac802154_config_ops`.
- Dependencies: cfg802154 APIs, RTNL, local internals from `ieee802154_i.h`, driver wrappers from `driver-ops.h`, and security helpers from `llsec`.
- Integration role: this is the userspace control-plane bridge. cfg802154 invokes these hooks in response to netlink/WPAN operations, and they update software state and/or program hardware through `drv_*` wrappers.
- Risks: association/disassociation modifies hardware filters mid-flow to avoid dropping replies; failures require rollback. Many setters just mutate `wpan_dev` state if hardware lacks certain offloads, so behavior depends on later transmit/receive paths honoring software state.
- Study notes: read `mac802154_config_ops` first to understand the public surface, then inspect the nontrivial flows: suspend/resume, association, and experimental LLSEC locking.
