# Research: sources/bpf-next/fs/xfs/xfs_exchmaps_item.h

Source group: `group-003700-687386533504`
Grouped report: `Docs/researches/groups/group-003700-687386533504_research.md`

## `sources/bpf-next/fs/xfs/xfs_exchmaps_item.h`
- Purpose: declares the in-core XMI/XMD log item structures and the deferred-add helper.
- Important symbols: `struct xfs_xmi_log_item`, `struct xfs_xmd_log_item`, caches `xfs_xmi_cache`/`xfs_xmd_cache`, `xfs_exchmaps_defer_add`.
- Integration role: header-level contract between exchange-range logic and the generic deferred logging/recovery machinery.
- Study notes: comments clarify the protocol: intent logged in the first rolled transaction, done item logged with the mapping updates that complete the exchange.
