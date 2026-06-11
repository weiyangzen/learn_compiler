# Research: sources/bpf-next/fs/ubifs/ubifs-media.h

Source group: `group-003679-6c6927028da1`
Grouped report: `Docs/researches/groups/group-003679-6c6927028da1_research.md`

## `sources/bpf-next/fs/ubifs/ubifs-media.h`
- Defines the UBIFS on-flash ABI: node magic/versioning, area layout, key formats, node type enums, and every packed node structure written to flash.
- Important constants are format gates (`UBIFS_FORMAT_VERSION`, `UBIFS_RO_COMPAT_VERSION`), geometry minima (`UBIFS_MIN_LEB_SZ`, `UBIFS_MIN_LEB_CNT`), key/node sizing (`UBIFS_MAX_KEY_LEN`, `UBIFS_*_NODE_SZ`), and feature flags for compression, encryption, authentication, and superblock/master semantics.
- `enum` value coupling matters: key types and node types for inode/data/dent/xent must stay aligned, and node type values are used as array indexes, so contiguity is part of the ABI.
- Integration role: this header is the serialization contract consumed by UBIFS I/O, journal, replay, index, LPT, authentication, and mount-time validation code.
- Main risks are ABI fragility and padding discipline. Several structs explicitly warn that changing padding requires updating helper zeroing functions elsewhere; all structs are `__packed` and little-endian, so consumers must not rely on native alignment.
- Study notes: focus on `struct ubifs_ch`, `ubifs_ino_node`, `ubifs_sb_node`, `ubifs_mst_node`, `ubifs_idx_node`, and how authentication extends branch/node payloads without changing fixed struct members.
