# Research: sources/bpf-next/drivers/md/dm-vdo/constants.h

Source group: `group-002084-7b022fff2d35`
Grouped report: `Docs/researches/groups/group-002084-7b022fff2d35_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/constants.h`
- Purpose: centralizes compile-time constants for block-map geometry, journal sizing, slab limits, queue defaults, and physical block sizing.
- Important symbols/configuration: `VDO_BLOCK_MAP_ENTRIES_PER_PAGE = 812`, `VDO_BLOCK_MAP_TREE_HEIGHT = 5`, `DEFAULT_VDO_BLOCK_MAP_TREE_ROOT_COUNT = 60`, `VDO_LOCK_MAP_CAPACITY = 10000`, `VDO_BLOCK_SIZE = 4096`, `VDO_ZERO_BLOCK = 0`, and various thread/zone/slab maxima.
- Dependencies visible here: Linux block-layer sector sizing via `blkdev.h`, plus VDO numeric types.
- Integration role: these constants shape the forest math, cache page sizing, LBN/PBN calculations, and resource-pool limits seen elsewhere.
- Risks: block-map layout constants are structural; changing them would affect on-disk interpretation, page indexing, and bounds assumptions throughout the implementation.
- Study notes: for the files shown, the most relevant constants are block size, entries-per-page, tree height/root count, and lock-map capacity.
