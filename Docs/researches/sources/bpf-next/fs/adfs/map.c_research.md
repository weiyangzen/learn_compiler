# Research: sources/bpf-next/fs/adfs/map.c

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/adfs/map.c`
Purpose: parses and validates the ADFS free-space/object map and translates fragment IDs to physical blocks. Key symbols: `GET_FRAG_ID`, `lookup_zone()`, `scan_free_map()`, `scan_map()`, `adfs_map_lookup()`, `adfs_read_map()`, `adfs_free_map()`.
Dependencies: buffer cache, bitops, endian helpers, `signed_asl`, `adfs_error`, `adfs_disc_size()`, `adfs_map_discrecord()`, and superblock-private fields populated from the disc record. Integration role: this is the allocator/map decoder used by block lookup and statfs.
Risks: corruption handling is mostly error logging plus `0`/`-EIO`; `DEFINE_RWLOCK(adfs_map_lock)` suggests concurrent readers are expected, but visible code only uses read locking in lookup paths. Study notes: the map format is bitstream-based and free space is encoded as a linked list of fragments; zonecheck and crosscheck are explicit integrity checks before the map is accepted.
