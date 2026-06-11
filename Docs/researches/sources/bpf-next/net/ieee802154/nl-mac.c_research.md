# Research: sources/bpf-next/net/ieee802154/nl-mac.c

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/ieee802154/nl-mac.c`
Legacy netlink handlers for MAC/MLME operations, interface enumeration, MAC parameter updates, and extensive LLSEC table management. Important symbols include `ieee802154_nl_get_dev()`, request handlers like `associate_req`, `start_req`, `scan_req`, `set_macparams`, and the LLSEC parse/fill/dump/add/delete helpers for keys, devices, devkeys, and security levels. It depends on netdevice/MLME ops, legacy policy definitions, and driver-provided `llsec` callbacks; integration-wise it is the main userspace control surface for the older API. Risks are high due to large attribute-validation surface, mixed locking (`rtnl`, device refs, LLSEC table locks), and duplication with newer `nl802154` concepts.
