# Research: sources/bpf-next/fs/btrfs/uuid-tree.h

Source group: `group-003548-403150f49bef`
Grouped report: `Docs/researches/groups/group-003548-403150f49bef_research.md`

## `sources/bpf-next/fs/btrfs/uuid-tree.h`
Purpose: public declarations for UUID tree operations.

Important symbols/configuration: exposes add/remove/check-overflow/iterate/create/scan-kthread entrypoints. Types are intentionally narrow: callers provide raw UUID bytes, key `type`, and `subid`.

Dependencies: only forward-declares `btrfs_trans_handle` and `btrfs_fs_info`.

Integration role: boundary between generic Btrfs code and the UUID tree maintenance/query subsystem.

Risks: the header does not abstract key types, so callers must provide valid `BTRFS_UUID_KEY_*` values from elsewhere.

Study notes: the API separates transactional mutation (`add`, `remove`) from filesystem-wide maintenance (`iterate`, `create`, scan thread).
