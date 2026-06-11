# Research: sources/bpf-next/fs/gfs2/bmap.h

Source group: `group-003587-5c58269d2986`
Grouped report: `Docs/researches/groups/group-003587-5c58269d2986_research.md`

## `sources/bpf-next/fs/gfs2/bmap.h`
- Purpose: exports block-mapping/iomap/truncate interfaces and a reservation-size helper.
- Important symbols/config: `gfs2_write_calc_reserv`, `gfs2_block_map`, `gfs2_iomap_{get,alloc}`, `gfs2_get_extent`, `gfs2_alloc_extent`, `gfs2_setattr_size`, `__gfs2_punch_hole`, exported iomap ops objects.
- Dependencies/integration: `gfs2_write_calc_reserv` encodes a conservative reservation model based on filesystem block size, data blocks, and indirect tree depth.
- Risks: reservation helper intentionally overestimates (`+3`, `3 * (max_height - 1)`), so callers must treat it as capacity planning, not exact accounting.
- Study notes: this header is the visible API surface for most allocation/mapping logic in `bmap.c`.
