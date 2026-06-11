# Research: sources/bpf-next/fs/btrfs/scrub.h

Source group: `group-003542-aae751c053e4`
Grouped report: `Docs/researches/groups/group-003542-aae751c053e4_research.md`

## `sources/bpf-next/fs/btrfs/scrub.h`

Purpose: small public header declaring the scrub control API for the rest of Btrfs.

Important symbols/configuration:
- `btrfs_scrub_dev(...)`: main entry to start scrub or device-replace copying on a device/range, optionally readonly, and optionally returning `btrfs_scrub_progress`.
- `btrfs_scrub_pause(...)`, `btrfs_scrub_continue(...)`: global pause/resume hooks.
- `btrfs_scrub_cancel(...)`: cancel all running scrub work for an fs.
- `btrfs_scrub_cancel_dev(...)`: cancel scrub for one device.
- `btrfs_scrub_progress(...)`: snapshot active progress for one device.

Dependencies:
- Only forward declarations of `struct btrfs_fs_info`, `struct btrfs_device`, and `struct btrfs_scrub_progress`, plus kernel `u64`/`bool` types through `<linux/types.h>`.

Integration role:
- Defines the interface boundary between scrub implementation and callers elsewhere in Btrfs. The header is intentionally narrow; all policy and mechanics live in `scrub.c`.

Risks:
- API is stateful and tied to internal fs/device lifecycle; callers must expect runtime errors like “not connected”, “in progress”, or cancel/pause races as implemented in `scrub.c`.
- The header does not document locking or context requirements, so correct use depends on reading the implementation/call sites.

Study notes:
- This header is purely declarative. To understand semantics, read `btrfs_scrub_dev()` and the cancel/pause helpers in `scrub.c`.
