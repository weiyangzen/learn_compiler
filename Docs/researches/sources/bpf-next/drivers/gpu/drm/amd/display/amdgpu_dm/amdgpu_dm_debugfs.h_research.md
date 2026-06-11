# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_debugfs.h

Source group: `group-001375-9515705b1532`
Grouped report: `Docs/researches/groups/group-001375-9515705b1532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_debugfs.h`
- Purpose: public header for DM debugfs initialization hooks.
- Important symbols: declares `connector_debugfs_init()`, `dtn_debugfs_init()`, and `crtc_debugfs_init()`.
- Dependencies: includes `amdgpu.h` and `amdgpu_dm.h` for `amdgpu_device`, `amdgpu_dm_connector`, and DRM CRTC types.
- Integration role: consumed by DM init paths that create per-connector, per-CRTC, and per-device debugfs nodes.
- Risks: none in the header itself; it is thin and purely declarative.
- Study notes: useful as the top-level index for where debugfs registration enters the DM subsystem.
