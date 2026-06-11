# Research: sources/bpf-next/net/lapb/Kconfig

Source group: `group-004086-be5db6f48ee8`
Grouped report: `Docs/researches/groups/group-004086-be5db6f48ee8_research.md`

## `sources/bpf-next/net/lapb/Kconfig`
Defines `CONFIG_LAPB` as a tristate for the X.25 LAPB data-link layer, with help text explaining Ethernet-only support in Linux and pointing to the LAPB docs. Integration role is top-level enablement for the LAPB stack; study note is that it is generic LAPB, while actual media support is expected elsewhere.
