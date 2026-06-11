# Research: sources/bpf-next/net/ieee802154/Kconfig

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/ieee802154/Kconfig`
Top-level IEEE 802.15.4 menu and feature toggles. Important options are `IEEE802154`, socket support, experimental `NL802154`, and inclusion of the 6LoWPAN sub-Kconfig. Integration role is feature composition for the whole subsystem. Study note: it shows that legacy `ieee802154_*` netlink and newer `nl802154` can coexist, with the latter partly gated as experimental.
