# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_irq_params.h

Source group: `group-001375-9515705b1532`
Grouped report: `Docs/researches/groups/group-001375-9515705b1532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_irq_params.h`
- Purpose: defines per-CRTC interrupt/runtime state cached by DM.
- Important symbols:
  - `struct dm_irq_params` holds flip/vblank bookkeeping, `mod_vrr_params`, current `dc_stream_state *`, active plane count, self-refresh permission, and `mod_freesync_config`.
  - Under `CONFIG_DEBUG_FS`, it also stores CRC/debug state including `crc_src`, `crc_poly_mode`, and secure-display `window_param[]` / `crc_window_activated`.
- Dependencies: includes `amdgpu_dm_crc.h`; also depends on VRR/Freesync and stream types defined elsewhere.
- Integration role: mutable per-CRTC state shared across interrupt handling, vblank/VRR logic, and debugfs secure-display controls.
- Risks: state is partly modified under spinlock/event-lock and partly under broader DM locking in other files, so consistency depends on external discipline.
- Study notes: this header ties directly into the CRC-window debugfs code in `amdgpu_dm_debugfs.c` and to ISM/self-refresh decisions via `allow_sr_entry`.
