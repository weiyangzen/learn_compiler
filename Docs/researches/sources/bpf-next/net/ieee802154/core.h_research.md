# Research: sources/bpf-next/net/ieee802154/core.h

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/ieee802154/core.h`
Internal definition of `struct cfg802154_registered_device` and lookup helpers. The struct binds driver ops, lifecycle counters, interface lists/generations, and the embedded `wpan_phy`, with alignment requirements for `wpan_phy_priv()` usage. Integration role is to standardize the internal driver object shared by control and dataplane code. Study note: the comments about protection domains and field ordering matter for any future modification.
