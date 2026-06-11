# Research: sources/bpf-next/drivers/gpu/drm/display/drm_dp_aux_dev.c

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/display/drm_dp_aux_dev.c`
- Purpose: exposes each registered DP AUX channel as a character device `/dev/drm_dp_auxN` for userspace DPCD reads/writes.
- Important symbols/config: `struct drm_dp_aux_dev` tracks minor, `drm_dp_aux *`, refcount, and `usecount`; `auxdev_read_iter()`/`auxdev_write_iter()` chunk operations to `DP_AUX_MAX_PAYLOAD_BYTES` and cap seek range at 1 MiB; registration allocates an IDR slot and creates a class device; unregister removes IDR entry, waits for active use to drain, and destroys the device.
- Dependencies/integration/risk/study notes: depends on chrdev/class infrastructure and DPCD helpers; integration role is optional helper under `CONFIG_DRM_DISPLAY_DP_AUX_CHARDEV`; risks are concurrency around unregister/usecount, raw userspace access to arbitrary DPCD offsets, and no policy beyond device-node permissions.
