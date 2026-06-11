# Research: sources/bpf-next/drivers/md/dm-snap-transient.c

Source group: `group-002082-3a4c0c2c6b99`
Grouped report: `Docs/researches/groups/group-002082-3a4c0c2c6b99_research.md`

## `sources/bpf-next/drivers/md/dm-snap-transient.c`
- Purpose: non-persistent snapshot exception store; keeps only an allocation cursor and never persists metadata.
- Important symbols: `struct transient_c { sector_t next_free; }`; `transient_prepare_exception()` allocates from free space on the COW device by chunk-sized sector increments.
- Integration role: registers `"transient"` and legacy `"N"` exception-store types with only `ctr/dtr/read_metadata/prepare_exception/commit_exception/usage/status`.
- Behavior: `read_metadata()` is a no-op; `commit_exception()` immediately invokes callback success/failure using the passed `valid` flag; `metadata_sectors` is always zero in `transient_usage()`.
- Dependencies: uses `dm-exception-store.h`, `dm_snap_cow()`, `get_dev_size()`, and basic allocation helpers.
- Risks/study notes: no merge support hooks are provided, so snapshot-merge depends on store-type checks elsewhere; failure path returns `-1` on ENOSPC rather than a more specific errno.
