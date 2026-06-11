# Research: sources/bpf-next/net/ieee802154/6lowpan/Kconfig

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/ieee802154/6lowpan/Kconfig`
Build knob for `CONFIG_IEEE802154_6LOWPAN`, gated on generic `6LOWPAN`. Its role is purely configuration: enabling the IEEE 802.15.4-specific 6LoWPAN module. Risk/study note: this file is simple, but it explains the feature boundary between generic 6LoWPAN support and this link-layer binding.
