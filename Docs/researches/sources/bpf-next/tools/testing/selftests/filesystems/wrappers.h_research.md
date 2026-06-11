# Research: sources/bpf-next/tools/testing/selftests/filesystems/wrappers.h

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/wrappers.h`
Purpose: raw syscall wrappers and compatibility constants for new mount API and mount-related statx extensions.

Important symbols/configuration: wrappers for `fsopen`, `fsconfig`, `fsmount`, `mount`, `move_mount`, `open_tree`; arch-specific fallback syscall numbers for `move_mount` and `open_tree`; fallbacks for `STATX_MNT_ID_UNIQUE`, `MOVE_MOUNT_*`, `OPEN_TREE_*`, `AT_RECURSIVE`.

Dependencies: kernel UAPI headers and `syscall()`.

Integration role: lets selftests target newer kernel features even with older libc/kernel-header combinations.

Risks: correctness depends on syscall number tables matching the running architecture. It does not wrap every new mount syscall, only the subset used here.

Study notes: many filesystem tests depend on this header more than on libc mount helpers.
