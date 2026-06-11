# Research: sources/bpf-next/net/ieee802154/6lowpan/core.c

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/ieee802154/6lowpan/core.c`
Registers the `lowpan` rtnl link type and manages the lifecycle of lowpan netdevices bound to underlying WPAN devices. Important symbols are `lowpan_setup()`, `lowpan_newlink()`/`lowpan_dellink()`, `lowpan_open()`/`lowpan_stop()` with global `open_count`, and the notifier that deletes lowpan devices when the backing WPAN device unregisters. It depends on `6lowpan_i.h`, generic lowpan helpers, rtnetlink, and IEEE 802.15.4 device state; integration-wise it is the top-level module init/exit and virtual-interface creator. Risks: `open_count` is global across devices, so RX packet-type registration is subsystem-wide not per-netdev; lifetime handling with backing `wdev` references and `wdev->ieee802154_ptr->lowpan_dev` must stay consistent.
