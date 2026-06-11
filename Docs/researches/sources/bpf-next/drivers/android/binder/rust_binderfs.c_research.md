# Research: sources/bpf-next/drivers/android/binder/rust_binderfs.c

Source group: `group-001039-a4ed9cd15987`
Grouped report: `Docs/researches/groups/group-001039-a4ed9cd15987_research.md`

## `sources/bpf-next/drivers/android/binder/rust_binderfs.c`
- Purpose: binderfs implementation for the Rust Binder module, including filesystem registration, binder-control handling, per-device creation, feature files, and binder_logs views.
- Important symbols: `binderfs_binder_device_create`, `binder_ctl_ioctl`, `binderfs_evict_inode`, mount option parsing/reconfigure, `binderfs_fill_super`, `init_binder_features`, `init_binder_logs`, `init_rust_binderfs`.
- Dependencies: calls Rust exports `rust_binder_new_context`, `rust_binder_remove_context`, `rust_binder_fops`, and proc/stat/state show fops; depends on `rust_binder_internal.h`.
- Integration role: owns device-node lifecycle and filesystem surface presented to userspace; Rust Binder proper is mounted and reached through this C frontend.
- Risks: resource unwind paths are long and manual: minor IDs, `binder_device`, Rust context, inode, and dentry must stay balanced. Mount-option and namespace behavior (`max`, `stats=global`, reserved minors) directly affects device availability.
- Study notes: `binderfs_binder_device_create` is the key create path; `binderfs_fill_super` shows default device auto-creation from `rust_devices`; `init_binder_features` exposes supported feature toggles as read-only files.
