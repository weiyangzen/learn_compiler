# Research: sources/bpf-next/fs/btrfs/accessors.c

Source group: `group-003528-9e763b4e4419`
Grouped report: `Docs/researches/groups/group-003528-9e763b4e4419_research.md`

## `sources/bpf-next/fs/btrfs/accessors.c`
- Purpose: implements low-level typed getters/setters for Btrfs on-disk structures stored inside `extent_buffer`s, including support for fields that cross folio boundaries.
- Key symbols: `DEFINE_BTRFS_SETGET_BITS(8/16/32/64)` generates `btrfs_get_*`/`btrfs_set_*`; `report_setget_bounds()` logs invalid member access; `memcpy_split_src()` and the cross-folio branches handle metadata nodes larger than a page; `btrfs_node_key()` reads a node key via `read_eb_member`.
- Integration/risk notes: depends on `extent_io.h`, `fs.h`, `messages.h`, and the pointer-as-offset convention used across Btrfs tree code. This file is ABI-sensitive because it interprets on-disk little-endian layouts directly; the main risks are silent corruption if offsets/lengths are wrong and subtle cross-page cases when `INLINE_EXTENT_BUFFER_PAGES != 1`.
