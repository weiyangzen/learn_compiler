# Research: sources/bpf-next/tools/testing/selftests/filesystems/mount-notify/mount-notify_test.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/mount-notify/mount-notify_test.c`
Purpose: tests fanotify mount namespace notifications (`FAN_MNT_ATTACH`/`FAN_MNT_DETACH`) for bind mounts, moves, propagation trees, `fsmount`, reparenting, `rmdir`-triggered detach, and `pivot_root`.

Important symbols/configuration: fixture `fanotify`; per-group `fanotify_init(FAN_REPORT_MNT | FAN_NONBLOCK, 0)`; helper parsers `expect_notify*`, `verify_mount_ids`, `check_mounted`, `setup_mount_tree`; and scenario tests `bind`, `move`, `propagate`, `fsmount`, `reparent`, `rmdir`, `pivot_root`.

Dependencies/integration: fanotify mount-namespace marks (`FAN_MARK_MNTNS`), `listmount`/`statmount`, chrooted tmpfs sandbox, and standard mount-manipulation syscalls. It validates the event model rather than the mounts alone.

Risks/study notes: only the first fanotify group is expected to retain marks; the others deliberately remove/flush them and must return `EAGAIN`. Event parsing assumes exactly one `fanotify_event_info_mnt` payload per event, matching the tested reporting mode.
