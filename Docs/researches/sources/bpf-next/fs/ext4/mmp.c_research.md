# Research: sources/bpf-next/fs/ext4/mmp.c

Source group: `group-003573-565b9cc79445`
Grouped report: `Docs/researches/groups/group-003573-565b9cc79445_research.md`

## `sources/bpf-next/fs/ext4/mmp.c`
Purpose: ext4 MMP (multiple mount protection) implementation. It validates, writes, and periodically refreshes the dedicated MMP block so a filesystem is not safely mounted by multiple nodes at once.

Important symbols/configuration:
- Checksum helpers: `ext4_mmp_csum()`, `ext4_mmp_csum_verify()`, `ext4_mmp_csum_set()` gate integrity when `metadata_csum` is enabled.
- IO helpers:
  - `read_mmp_block()` forces a disk read of the MMP block, bypassing stale cache assumptions by clearing `uptodate`.
  - `write_mmp_block_thawed()` submits synchronous metadata-priority writes; `write_mmp_block()` wraps it with freeze protection.
- Background updater: `kmmpd()` periodically advances `mmp_seq`, updates timestamp/node/device identity, and self-checks if writes appear delayed.
- Lifecycle:
  - `ext4_multi_mount_protect()` performs startup validation, wait/re-read arbitration, writes a fresh random sequence, and starts `kmmpd`.
  - `ext4_stop_mmpd()` stops the thread and releases the retained buffer head.
- Sequence generation: `mmp_new_seq()` avoids values above `EXT4_MMP_SEQ_MAX`.

Dependencies:
- Uses ext4 checksum helpers, mount feature checks, buffer_head/block IO, kernel thread APIs, utsname, timing/jiffies, and freeze-aware superblock write guards.
- Reads MMP parameters from the on-disk superblock, notably `s_mmp_block` and `s_mmp_update_interval`.

Integration role:
- Called during mount/remount to arbitrate ownership of the filesystem before normal operation proceeds.
- `kmmpd` keeps the MMP heartbeat alive during mount lifetime and writes `EXT4_MMP_SEQ_CLEAN` on clean shutdown.
- Error/reporting paths use `dump_mmp_msg()` / `__dump_mmp_msg()` to surface prior node/device/timestamp context.

Risks:
- Failure to write or re-read the MMP block reliably leads to mount refusal or forced abort; this is intentionally conservative.
- `ext4_multi_mount_protect()` includes timed waits based on advertised intervals; large/stale `mmp_check_interval` values can slow mounts noticeably.
- Detection is based on sequence and nodename/device identity in the MMP block; correctness depends on actual device visibility and synchronous IO semantics.
- If the feature is disabled while `kmmpd` runs, the thread exits with a warning; callers must stop it cleanly.

Study notes:
- Read the startup handshake in `ext4_multi_mount_protect()` together with the steady-state loop in `kmmpd()`.
- The distinction between `write_mmp_block_thawed()` and `write_mmp_block()` matters: mount-time writes rely on `s_umount` protection instead of extra freeze guards.
- `read_mmp_block()` is intentionally stricter than ordinary buffered reads; it is verifying liveness, not just reading metadata.
