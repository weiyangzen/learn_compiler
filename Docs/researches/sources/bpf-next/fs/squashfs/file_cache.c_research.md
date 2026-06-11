# Research: sources/bpf-next/fs/squashfs/file_cache.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/file_cache.c`
- Purpose: datablock read strategy that decompresses into an intermediate cache entry and then copies into page cache.
- Important symbols: `squashfs_readpage_block()`.
- Dependencies: `squashfs_get_datablock()`, `squashfs_copy_cache()`, read-page cache from `cache.c`.
- Integration role: selected by `CONFIG_SQUASHFS_FILE_CACHE`; complements `file.c`’s generic higher-level read logic.
- Risks: extra memcpy and cache-entry pressure, but simpler page handling than direct decompression.
- Study notes: this is the “traditional” path described in Kconfig.
