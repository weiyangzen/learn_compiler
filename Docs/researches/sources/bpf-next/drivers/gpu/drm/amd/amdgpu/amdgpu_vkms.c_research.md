# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vkms.c

Source group: `group-001332-dcbb5932e9dd`
Grouped report: `Docs/researches/groups/group-001332-dcbb5932e9dd_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vkms.c`
- Purpose: embeds a minimal virtual KMS implementation inside `amdgpu`, giving devices without usable display hardware an atomic DRM display path with a simulated vblank source.
- Important symbols/config: `amdgpu_vkms_vblank_simulate()` drives `hrtimer`-based vblank; `amdgpu_vkms_enable_vblank()/disable_vblank()/get_vblank_timestamp()` connect to DRM vblank core; `amdgpu_vkms_conn_get_modes()` exposes a fixed set of CVT-generated modes and prefers `XRES_DEF`/`YRES_DEF`; `amdgpu_vkms_mode_funcs` wires framebuffer creation and atomic helpers; `amdgpu_vkms_ip_block` registers the block as `AMD_IP_BLOCK_TYPE_DCE`.
- Dependencies: heavy use of DRM helpers (`atomic`, `simple_kms`, `vblank`, GEM framebuffer helpers), plus `amdgpu_bo` pin/GART allocation, display mode property creation, and legacy DCE disable hooks (`dce_v6/v8/v10_0_disable_dce`).
- Integration role: `sw_init` allocates per-CRTC `amdgpu_vkms_output`, configures mode limits/shadow preference, creates planes/CRTCs/connectors/encoders, initializes DRM vblank polling, and marks mode config initialized; `hw_init` disables real DCE blocks on supported ASICs.
- Risks: framebuffer prepare/cleanup pins BOs and allocates GART even though scanout is virtual, so correctness still depends on core BO lifecycle; `amdgpu_vkms_plane_atomic_update()` is intentionally empty, so only timing/event semantics are modeled; partial init failures in `sw_init` return early without local unwind of already-created outputs, relying on later global cleanup.
- Study notes: follow the path `output_init -> plane_init/crtc_init/connector_init`; the “virtual” behavior is mostly DRM plumbing plus timer-driven vblank, not a software compositor.
