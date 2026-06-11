# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/index-layout.c

Source group: `group-002087-5c6436b24533`
Grouped report: `Docs/researches/groups/group-002087-5c6436b24533_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/index-layout.c`
- Purpose: owns the on-disk single-file UDS layout, including superblock/header/config/volume/save/seal regions and per-save subregions. Key types are `struct index_layout`, `layout_region`, `region_table`, `index_save_layout`, `super_block_data`; key entry points are `uds_make_index_layout()`, `uds_save_index_state()`, `uds_load_index_state()`, `uds_discard_open_chapter()`, `uds_open_volume_bufio()`.
- Dependencies and integration: uses `io-factory` buffered I/O, config serialization, `open-chapter` save/load, `volume-index` save/load, numeric encode/decode helpers, MurmurHash-based nonce generation, and geometry-derived sizing. It sits between index startup/shutdown and raw storage, validating region kinds/instances, versions, nonces, offsets, and block counts.
- Risks/study notes: layout compatibility is version-gated but only partially supports historical formats (`SUPER_VERSION_*`, converted version 7 offsets); corruption handling is strict and centralized in reconstruction/verification paths. Save-slot selection alternates via “oldest valid save”, so study `validate_index_save_layout()`, `instantiate_index_save_layout()`, and `load_super_block()/reconstitute_layout()` to understand crash recovery semantics.
