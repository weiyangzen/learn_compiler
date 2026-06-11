# Research: sources/bpf-next/fs/affs/amigaffs.c

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/affs/amigaffs.c`
Purpose: core AFFS metadata-manipulation helpers for hash chains, hard-link chains, checksums, timestamp conversion, protection-bit mapping, and basic validation/name utilities. Key symbols: `affs_insert_hash()`, `affs_remove_hash()`, `affs_remove_header()`, `affs_fix_checksum()`, `affs_secs_to_datestamp()`, `affs_prot_to_mode()`, `affs_mode_to_prot()`, `affs_check_name()`.
Dependencies: AFFS on-disk structures/macros, bitmap freeing, inode lookup, dcache alias iteration, metadata dirty tracking, and VFS timestamp/version helpers. Integration role: shared mutation layer used by namei/inode/file code.
Risks: link removal and header replacement paths are intricate and rely on lock ordering (`i_link_lock`, dir hash lock); any checksum mistake corrupts metadata. Study notes: Amiga protection semantics are partly inverted for owner bits; `affs_error()` forcibly remounts read-only on serious corruption.
