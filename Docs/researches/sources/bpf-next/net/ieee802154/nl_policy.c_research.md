# Research: sources/bpf-next/net/ieee802154/nl_policy.c

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/ieee802154/nl_policy.c`
Defines the legacy `ieee802154_policy` for generic-netlink attribute validation. It covers device/PHY identifiers, addressing fields, scan/start parameters, MAC tuning knobs, and legacy LLSEC attribute shapes. Integration role is central input sanitation for `netlink.c` + `nl-mac.c`/`nl-phy.c`. Risk: some lengths/types are hard-coded protocol assumptions; policy drift would break userspace compatibility or expose parser bugs.
