# Research: sources/bpf-next/tools/testing/selftests/filesystems/overlayfs/dev_in_maps.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/overlayfs/dev_in_maps.c`
Purpose: verifies that `/proc/self/maps` reports device/inode for an mmap’d overlayfs file consistently with `statx()`.

Important symbols/configuration: `get_file_dev_and_inode()` parses `/proc/self/maps`; `ovl_mount()` constructs tmpfs-backed overlayfs using new mount API syscalls; `test()` creates `test`, mmaps it, compares `stx_dev_major/minor` and `stx_ino` from maps vs `statx`.

Dependencies: `../wrappers.h` syscall wrappers (`fsopen`, `fsconfig`, `fsmount`, `move_mount`, `mount`), `log.h` result helpers, `kselftest.h`.

Integration role: regression coverage for userspace observability of overlay-backed mappings, not overlay data correctness itself.

Risks: assumes `/tmp` is available and can host moved detached mounts; leaks cleanup to a private mount namespace rather than explicit teardown. `/proc/self/maps` parsing is format-sensitive and only matches mapping start address exactly.

Study notes: the comment “overlayfs can't be constructed on top of a detached mount” explains why the tmpfs is first moved onto `/tmp`.
