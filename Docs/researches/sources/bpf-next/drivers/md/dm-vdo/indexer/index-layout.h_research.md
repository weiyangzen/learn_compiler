# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/index-layout.h

Source group: `group-002087-5c6436b24533`
Grouped report: `Docs/researches/groups/group-002087-5c6436b24533_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/index-layout.h`
- Purpose: public interface for layout lifecycle, persistence, and volume-region access; keeps `struct index_layout` opaque.
- Important API: `uds_make_index_layout()`, `uds_free_index_layout()`, `uds_replace_index_layout_storage()`, state save/load helpers, `uds_get_volume_nonce()`, and `uds_open_volume_bufio()`.
- Integration/risk: this header defines the contract consumed by `index.c` and `volume` code; most invariants are hidden in the `.c`, so callers only control create-vs-load and storage replacement.
