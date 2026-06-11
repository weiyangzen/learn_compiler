# Research: sources/bpf-next/fs/btrfs/fs.c

Source group: `group-003537-18c3c171bb6d`
Grouped report: `Docs/researches/groups/group-003537-18c3c171bb6d_research.md`

## `sources/bpf-next/fs/btrfs/fs.c`
- Purpose: shared filesystem-level helpers in this subset, mainly checksum dispatch and exclusive-operation / feature-flag state management.
- Important symbols: checksum table `btrfs_csums[]`; helpers `btrfs_csum_type_size`, `btrfs_super_csum_size`, `btrfs_super_csum_name`, `btrfs_csum`, `btrfs_csum_init/update/final`; block-size policy `btrfs_supported_blocksize`; exclusive-op helpers `btrfs_exclop_start*`, `btrfs_exclop_finish`, `btrfs_exclop_balance`; feature flag mutators `__btrfs_set/clear_fs_incompat` and `__btrfs_set/clear_fs_compat_ro`.
- Dependencies/integration: relies on crypto/hash primitives (`crc32c`, `xxh64`, `sha256`, `blake2b`) and `fs_info->super_copy` / `super_lock`. Free-space-tree code uses the compat-ro flag setters/queries defined here.
- Risks/study notes: checksum type validity is assumed to have been checked at mount, so invalid types hit `BUG()`. Feature-flag setters are idempotent but mutate the in-memory superblock and raise `BTRFS_FS_FEATURE_CHANGED`, which is important for anything toggling free-space-tree or cache-v1 behavior.
