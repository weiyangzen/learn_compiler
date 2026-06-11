# Research: sources/bpf-next/fs/exfat/misc.c

Source group: `group-003565-90627227a086`
Grouped report: `Docs/researches/groups/group-003565-90627227a086_research.md`

## `sources/bpf-next/fs/exfat/misc.c`
- Purpose: misc shared helpers for error policy, timestamp conversion, checksum computation, buffer-head update, and chain struct copying.
- Important symbols: `__exfat_fs_error()` implements mount-option-dependent error handling (`continue`, `panic`, `remount-ro`); `exfat_get_entry_time()` and `exfat_set_entry_time()` convert between exFAT timestamps and `timespec64`; `exfat_calc_chksum16()` and `exfat_calc_chksum32()` implement on-disk checksum algorithms; `exfat_update_bh()`/`exfat_update_bhs()` dirty and optionally sync metadata buffers.
- Dependencies: uses `exfat_mount_options` and logging macros from `exfat_fs.h`.
- Integration role: low-level utility layer shared across directory, inode, FAT, and label/name code.
- Risks/study notes: time handling deliberately records `EXFAT_TZ_VALID` with zero offset on write, while reads honor either stored TZ or mount/system offset. The remount-ro path directly sets `SB_RDONLY` after reporting corruption.
