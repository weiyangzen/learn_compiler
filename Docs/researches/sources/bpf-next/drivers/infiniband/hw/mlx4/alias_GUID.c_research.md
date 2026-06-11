# Research: sources/bpf-next/drivers/infiniband/hw/mlx4/alias_GUID.c

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx4/alias_GUID.c`
- Purpose: manages SR-IOV alias GUID state via SA `GUIDInfo` records, caching, retry/backoff, slave notifications, and per-port workqueues.
- Key symbols/deps: `mlx4_ib_update_cache_on_guid_change`, `mlx4_ib_slave_alias_guid_event`, `aliasguid_query_handler`, `invalidate_guid_record`, `set_guid_rec`, `alias_guid_work`, init/destroy service functions; depends on `ib_sa`, mlx4 SR-IOV admin GUID storage, and multiple spinlock/workqueue domains.
- Risks/study notes: concurrency is the hard part here: async SA callbacks, delayed work, `going_down` state, and shared record bitmasks all interact; the main study path is `invalidate_guid_record -> alias_guid_work -> set_guid_rec -> aliasguid_query_handler -> notify/update cache`.
