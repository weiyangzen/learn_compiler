# Research: sources/bpf-next/fs/btrfs/messages.c

Source group: `group-003538-90eb625deebd`
Grouped report: `Docs/researches/groups/group-003538-90eb625deebd_research.md`

## `sources/bpf-next/fs/btrfs/messages.c`
- Purpose: Btrfs logging/error-reporting implementation, including fs-state stringification, error decoding, forced-readonly handling, ratelimited printk wrappers, 32-bit limit warnings, and fatal panic reporting.
- Important symbols: `btrfs_decode_error`, `__btrfs_handle_fs_error`, `_btrfs_printk`, `__btrfs_panic`, and on 32-bit builds `btrfs_warn_32bit_limit` / `btrfs_err_32bit_limit`. `fs_state_chars` maps `fs_info->fs_state` bits to single-character suffixes.
- Dependencies: `fs_info`, superblock state, discard stop, mount options (`PANIC_ON_FATAL_ERROR`), and standard printk/ratelimit infrastructure.
- Integration role: centralizes how Btrfs surfaces operational state and transitions into readonly-after-fatal-error behavior. Many other files rely on the macros in `messages.h`, which funnel into functions here.
- Risks: `__btrfs_handle_fs_error()` both logs and mutates filesystem state by forcing readonly once mounted; callers must use it only for fatal paths. Error reporting under mount vs post-mount differs. The per-loglevel ratelimiting means flooding lower priorities will not suppress higher ones.
- Study notes: useful for interpreting log format fields like `state ...` suffixes and why later operations often return `-EROFS` after an earlier hidden failure.
