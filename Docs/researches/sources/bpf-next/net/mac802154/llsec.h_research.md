# Research: sources/bpf-next/net/mac802154/llsec.h

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mac802154/llsec.h`
- Purpose: internal LLSEC object model and exported function surface for the mac802154 subsystem.
- Important symbols: `struct mac802154_llsec`, wrapper structs for key/device/device_key/seclevel, and public CRUD/encrypt/decrypt prototypes.
- Dependencies: kernel slab/hashtable/kref/spinlock infrastructure plus `af_ieee802154` and `ieee802154_netdev` types.
- Integration role: shared internal header for `llsec.c` and management/tx/rx call sites.
- Risks: comments make locking contract explicit only for `params`; all table mutation safety relies on external callers following mutex/RCU conventions.
- Study notes: `mac802154_llsec` stores params + visible PIB-style tables + two device hash tables for short and long address lookup.
