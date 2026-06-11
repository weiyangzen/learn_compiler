# Research: sources/bpf-next/net/ieee802154/nl-phy.c

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/ieee802154/nl-phy.c`
Legacy netlink handlers for PHY enumeration and adding/removing virtual 802.15.4 interfaces. Core routines are `ieee802154_nl_fill_phy()`, `ieee802154_list_phy()/dump_phy()`, and `ieee802154_add_iface()/del_iface()`. It depends on the core rdev list, `rdev-ops.h` wrappers, rtnetlink, and driver virtual-interface ops. Risks: string attributes must be NUL-terminated, add/delete paths juggle phy/device references and RTNL, and it still uses deprecated virtual-intf driver hooks.
