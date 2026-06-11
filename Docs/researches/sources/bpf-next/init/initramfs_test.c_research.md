# Research: sources/bpf-next/init/initramfs_test.c

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/init/initramfs_test.c`
- Purpose: KUnit coverage for `unpack_to_rootfs()` behavior using synthetic cpio images assembled in-memory.
- Important symbols: `struct initramfs_test_cpio`, `fill_cpio()`, tests for extraction, missing NUL in filename, file data, CRC handling, hardlinks without trailer, large entry counts, padded filenames, and `PATH_MAX` boundary handling.
- Dependencies/integration: uses `init_*` syscalls, `filp_open/kernel_read`, KUnit assertions, and `CONFIG_INITRAMFS_PRESERVE_MTIME` conditionals to verify timestamp semantics.
- Risks/study notes: tests document security-sensitive cases directly in comments, especially filename overrun prevention and leak handling for hardlink state.
