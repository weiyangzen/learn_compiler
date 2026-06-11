# Research: sources/bpf-next/net/ieee802154/pan.c

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/ieee802154/pan.c`
Implements PAN-association bookkeeping helpers on `wpan_dev`. Important symbols are `cfg802154_device_is_associated()`, parent/child match helpers, `cfg802154_get_free_short_addr()`, and `cfg802154_set_max_associations()`. It depends on `cfg802154` data structures and the association mutex, and integrates with nl802154 association/beacon logic by providing safe membership tests and allocator behavior. Risk/study note: the random short-address allocator loops until a free value is found and only checks current in-memory peers.
