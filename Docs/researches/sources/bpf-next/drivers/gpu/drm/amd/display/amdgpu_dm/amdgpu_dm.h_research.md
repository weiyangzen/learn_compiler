# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm.h

Source group: `group-001374-ada5817b1435`
Grouped report: `Docs/researches/groups/group-001374-ada5817b1435_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm.h`
- Purpose: central internal header for the AMDGPU Display Manager (DM), defining the DM-owned state objects that bridge DRM/KMS objects to DC/DAL display-core objects and DMUB firmware services.
- Important symbols: `struct amdgpu_display_manager` is the hub object and carries DC/DMUB handles, firmware buffers, IRQ handler tables, workqueues, backlight state, cached atomic/DC state, secure-display context, MST fake encoders, quirks, and GPU-memory bookkeeping. `struct amdgpu_dm_connector`, `struct dm_plane_state`, `struct dm_crtc_state`, `struct dm_connector_state`, and `struct dm_atomic_state` extend DRM state with AMD/DC-specific fields.
- Color/configuration surface: `enum amdgpu_transfer_function`, `AMDGPU_HDR_MULT_DEFAULT`, LUT size constants, `struct dsc_preferred_settings`, HDMI VSDB/FreeSync metadata, and per-plane color blobs/TF fields define the control surface consumed by `amdgpu_dm_color.c`.
- Dependencies: pulls in DRM core headers, DP MST helpers, writeback support, AMD DC/DAL types (`irq_types.h`, `signal_types.h`, `mod_info_packet.h`, `link_service_types.h`), firmware-facing DMUB types, and optional `CONFIG_DRM_AMD_SECURE_DISPLAY` data from `amdgpu_dm_crc.h`.
- Integration role: this header is the contract layer used across DM implementation files; function prototypes here cover connector state management, color property validation/programming, DMUB AUX/config transactions, stream validation, headless detection, GPU memory helpers, HDMI CEC, and DMI retrieval.
- Risks and study notes: this is concurrency-heavy state with many locks (`dc_lock`, `audio_lock`, `dpia_aux_lock`, IRQ spinlock), deferred work items, and fixed-size arrays (`AMDGPU_DM_MAX_CRTC`, `AMDGPU_DM_MAX_NUM_EDP`, `fused_io[8]`), so lifetime/order bugs are plausible; many behaviors are compile-time gated (`AMD_PRIVATE_COLOR`, `CONFIG_DRM_AMD_SECURE_DISPLAY`) and hardware-generation dependent.
