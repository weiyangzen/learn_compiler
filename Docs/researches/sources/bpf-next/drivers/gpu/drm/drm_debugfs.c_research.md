# Research: sources/bpf-next/drivers/gpu/drm/drm_debugfs.c

Source group: `group-001628-42c8d2416996`
Grouped report: `Docs/researches/groups/group-001628-42c8d2416996_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_debugfs.c`
- Purpose: debugfs infrastructure for DRM devices, minors, clients, connectors, CRTCs, encoders, GEM names, GPU VA dumps, and HDMI connector infoframes.
- Important symbols/configuration: root setup/teardown (`drm_debugfs_init_root()`, `drm_debugfs_remove_root()`), device/minor registration (`drm_debugfs_dev_init()`, `drm_debugfs_register()`), dynamic file helpers (`drm_debugfs_add_file[s]()`), client directories, connector force/EDID override files, VRR/output-bpc readouts, and per-HDMI infoframe readers.
- Dependencies: Linux debugfs/seq_file/uaccess, DRM master/file/client tracking, GEM name idr, GPUVM iteration, EDID override helpers, connector/CRTC/encoder debugfs sub-hooks, HDMI infoframe packing, and atomic connection mutex for live infoframe reads.
- Integration role: operational introspection surface for developers and tests. It ties together connector/CRTC/encoder objects and exposes mutable debug controls like connector force and EDID override, plus read-only diagnostics.
- Risks: debugfs is non-UAPI but still powerful. Writes here directly mutate live connector state (`force`, EDID override), and some readers depend on current connection/atomic state. There is also mixed usage of `dev->debugfs_root`, `minor->debugfs_root`, and global roots that matters for path layout.
- Study notes: notable implementation pattern is per-object directory creation during register paths in other files (`drm_debugfs_connector_add`, `drm_debugfs_crtc_add`, `drm_debugfs_encoder_add`). HDMI infoframe export distinguishes connector-stored audio infoframes from state-backed AVI/HDMI/HDR/SPD infoframes.
