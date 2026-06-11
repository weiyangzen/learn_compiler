# Research: sources/bpf-next/drivers/android/binderfs.c

Source group: `group-001040-f03b16f188da`
Grouped report: `Docs/researches/groups/group-001040-f03b16f188da_research.md`

## `sources/bpf-next/drivers/android/binderfs.c`
- **Purpose:** Binder filesystem implementation, including mount parsing, binder-control device, dynamic device node creation, feature files, and optional binder logs exposure.
- **Important symbols/config:** `binderfs_binder_device_create()`, `binder_ctl_ioctl()`, `binderfs_fill_super()`, mount options `max` and `stats=global`, feature booleans (`oneway_spam_detection`, `extended_error`, `freeze_notification`, `transaction_report`).
- **Dependencies:** VFS/fs_context APIs, IDA minor allocation, binder core device registration hooks, binder debugfs-style entry table.
- **Integration role:** User/admin-facing provisioning layer for binder devices and binderfs metadata. It wires binder core into a mountable filesystem namespace.
- **Risks:** Minor-number accounting and inode/device lifetime are shared across mount instances; error unwinding in device creation must stay balanced. `stats_mode` remount restrictions are enforced here.
- **Study notes:** Read `binderfs_fill_super()` for the mount-time object model, then `binderfs_binder_device_create()` for runtime device creation semantics.
