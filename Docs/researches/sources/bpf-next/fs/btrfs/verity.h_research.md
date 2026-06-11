# Research: sources/bpf-next/fs/btrfs/verity.h

Source group: `group-003548-403150f49bef`
Grouped report: `Docs/researches/groups/group-003548-403150f49bef_research.md`

## `sources/bpf-next/fs/btrfs/verity.h`
Purpose: declares the fs-verity-facing Btrfs interface and provides stubs when `CONFIG_FS_VERITY` is disabled.

Important symbols/configuration: under `CONFIG_FS_VERITY`, exports `btrfs_verityops`, `btrfs_drop_verity_items()`, and `btrfs_get_verity_descriptor()`. Without fs-verity, it returns success for drop and `-EPERM` for descriptor reads.

Dependencies: `linux/fsverity.h` only in enabled builds; otherwise `linux/errno.h`.

Integration role: compile-time feature gate that lets the rest of Btrfs call verity helpers without scattering `#ifdef`s.

Risks: disabled-build stubs intentionally change behavior: callers may see silent no-op cleanup and permission failure on descriptor queries.

Study notes: this header is the switch point for whether `fs/verity` integration exists at all in the build; useful when tracking callsites that must compile in both configurations.
