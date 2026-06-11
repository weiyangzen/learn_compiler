# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/volume-index.h

Source group: `group-002087-5c6436b24533`
Grouped report: `Docs/researches/groups/group-002087-5c6436b24533_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/volume-index.h`
- Purpose: declares volume-index data structures, stats, and mutation/query API.
- Important symbols: `NO_CHAPTER`, `struct volume_index_stats`, `volume_sub_index`, `volume_index_zone`, `volume_index`, and mutable `struct volume_index_record` used as the handle for lookup/update/remove operations.
- Integration/risk: this header exposes the lazy-update model explicitly: callers must first obtain a `volume_index_record`, then mutate through that handle. The public record carries internal state (`delta_entry`, `mutex`, subindex pointer), so lifetime/ownership assumptions matter when extending the code.
