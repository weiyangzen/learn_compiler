# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_debugfs.c

Source group: `group-001819-f5ae85451402`
Grouped report: `Docs/researches/groups/group-001819-f5ae85451402_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_debugfs.c`
- **Purpose:** Adds VC4 debugfs files during DRM device registration and provides a generic register-dump file helper.
- **Important symbols/config:** `vc4_debugfs_init()` conditionally installs HVS, BO, and V3D debugfs entries. `vc4_debugfs_add_regset32()` wraps `drm_debugfs_add_file()` for `debugfs_regset32`.
- **Dependencies:** DRM debugfs core, `drm_dev_enter()/drm_dev_exit()` for safe MMIO access, and per-block init helpers like `vc4_hvs_debugfs_init()`.
- **Integration role:** Shared utility used by CRTC/DPI/DSI late-register hooks to expose per-block register snapshots without duplicating seq-file code.
- **Risks:** Small file, but register dumping depends on valid runtime MMIO access; callers must provide stable `debugfs_regset32` storage.
- **Study notes:** This file is mainly infrastructure; the interesting part is where other VC4 blocks call `vc4_debugfs_add_regset32()`.
