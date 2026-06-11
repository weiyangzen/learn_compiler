# Research: sources/bpf-next/fs/ocfs2/super.c

Source group: `group-003647-08aa17123e39`
Grouped report: `Docs/researches/groups/group-003647-08aa17123e39_research.md`

## `sources/bpf-next/fs/ocfs2/super.c`
- Purpose: OCFS2 filesystem module entry point and mount lifecycle implementation: fs-context parsing, superblock probing/validation, `ocfs2_super` initialization, mount/remount/unmount, quotas, recovery, debugfs, and fatal error policy.
- Mount/configuration: `struct mount_options`, `ocfs2_param_spec`, and `ocfs2_parse_param()` define options such as heartbeat mode, `cluster_stack`, `localalloc`, `inode64`, quotas, coherency, reservation levels, and `journal_async_commit`. `ocfs2_check_set_options()` enforces feature compatibility.
- Core lifecycle: `ocfs2_fill_super()` probes the disk, initializes `ocfs2_super`, validates heartbeat/userspace stack constraints, mounts the volume via `ocfs2_mount_volume()`, creates sysfs/debugfs state, then enables quotas and orphan scanning. Teardown mirrors this in `ocfs2_dismount_volume()`.
- Important dependencies: cluster stack/DLM init, system inode lookup, journal init/load, local alloc recovery, replay-slot and orphan-scan infrastructure, debugfs, quota framework, and blockcheck/ECC validation.
- Error policy: `ocfs2_error()` / `ocfs2_abort()` ultimately route to `ocfs2_handle_error()`, which can return `-EIO`, remount readonly, or panic depending on mount options and severity.
- Risks: mount/unmount has many partial-failure cleanup branches; remount forbids changing several behaviors mid-flight; hard-readonly and userspace-stack validation are strict; `ocfs2_show_options()` appears to print `dir_resv_level` using `osb_resv_level` instead of `osb_dir_resv_level`; correctness depends on large cross-file state in `ocfs2_super`.
- Study note: read in this order: `ocfs2_init_fs_context()` -> `ocfs2_parse_param()` -> `ocfs2_fill_super()` -> `ocfs2_initialize_super()` -> `ocfs2_mount_volume()` -> `ocfs2_check_volume()`.
