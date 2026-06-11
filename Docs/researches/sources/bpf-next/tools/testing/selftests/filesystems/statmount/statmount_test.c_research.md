# Research: sources/bpf-next/tools/testing/selftests/filesystems/statmount/statmount_test.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/statmount/statmount_test.c`
Purpose: broad statmount/listmount ABI validation in a private chrooted namespace.

Important symbols/configuration: `setup_namespace()` creates `CLONE_NEWNS|CLONE_NEWUSER|CLONE_NEWPID`, remaps ids, bind-mounts a temp root, and `chroot()`s; helpers compare old/new mount IDs via `statx(STATX_MNT_ID[_UNIQUE])`; test set covers zero-mask, `STATMOUNT_MNT_BASIC`, `STATMOUNT_SB_BASIC`, string fields, mount options parsing, mount tree enumeration, and by-fd behavior on mounted and unmounted mounts.

Dependencies: `statmount.h`, `kselftest.h`, `statx`, `statfs`, `/proc/self/mountinfo`.

Integration role: the main ABI conformance test for statmount string layout, flags, mount ID relationships, and fd-based lookup semantics.

Risks: mountinfo parsing is brittle but deliberate; one bug stands out: `for (s = known_fs; s != NULL; s++)` should conceptually test `*s`, so the unknown-fs fallback is not very trustworthy. Cleanup depends on `atexit(cleanup_namespace)` after chroot manipulations.

Study notes: the string-boundary tests are especially valuable because they exercise exact-size vs short-buffer `EOVERFLOW` semantics. By-fd tests also show `STATMOUNT_MNT_POINT` may be absent when the path is unreachable from current root.
