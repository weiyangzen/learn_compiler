# Research: sources/bpf-next/security/apparmor/mount.c

Source group: `group-004193-0152c605ff24`
Grouped report: `Docs/researches/groups/group-004193-0152c605ff24_research.md`

## `sources/bpf-next/security/apparmor/mount.c`
- Purpose: mount/umount/pivot_root mediation and auditing, using DFA-backed mount rules over mountpoint path, source path/string, fs type, flags, and optional mount data.
- Important symbols: `audit_mount`, `match_mnt_flags`, `do_match_mnt`, `aa_remount`, `aa_bind_mount`, `aa_move_mount`, `aa_new_mount`, `aa_umount`, `aa_pivotroot`.
- Dependencies: path name generation from `path.c`, generic label/profile iteration macros, DFA matching from `match.c`, permission lookup/audit helpers, filesystem flag inspection (`FS_BINARY_MOUNTDATA`, `FS_REQUIRES_DEV`).
- Integration role: called from `lsm.c` superblock/mount hooks to translate VFS mount operations into AppArmor mount-class permission checks.
- Risks: rule matching order is significant and encoded in DFA structure; binary mount data bypasses text continuation matching; bind/move/new mount paths allocate multiple shared buffers and rely on correct cleanup; pivot_root can trigger label replacement via `aa_replace_current_label`.
- Study notes: `do_match_mnt` shows the exact rule input sequence. Audit strings in `mnt_info_table` are useful for understanding failure stages.
