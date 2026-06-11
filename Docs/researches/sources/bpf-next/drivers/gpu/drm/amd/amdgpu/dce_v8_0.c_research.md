# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/dce_v8_0.c

Source group: `group-001337-24f816f90142`
Grouped report: `Docs/researches/groups/group-001337-24f816f90142_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/dce_v8_0.c`
Purpose: full DCE 8.x display-engine implementation for several CIK-era ASICs. It wires the AMDGPU IP block lifecycle, DRM CRTC/encoder hooks, hotplug/pageflip/vblank IRQ handling, HDMI/AFMT audio, cursor/scanout programming, and display bandwidth/watermark calculations.

Important symbols/configuration:
- IP registration: `dce_v8_0_ip_funcs`, `dce_v8_*_ip_block`.
- Per-ASIC topology: `dce_v8_0_get_num_crtc()`, `dce_v8_0_early_init()` choose `num_crtc`, `num_hpd`, `num_dig`.
- Register maps: `crtc_offsets`, `hpd_offsets`, `dig_offsets`, `interrupt_status_offsets`, `vga_control_regs`, `pin_offsets`.
- DRM integration: `dce_v8_0_crtc_funcs`, `dce_v8_0_crtc_helper_funcs`, encoder helper tables, `dce_v8_0_display_funcs`.
- IRQ sources: `dce_v8_0_crtc_irq_funcs`, `dce_v8_0_pageflip_irq_funcs`, `dce_v8_0_hpd_irq_funcs`.
- Audio/HDMI path: `dce_v8_0_audio_*`, `dce_v8_0_afmt_*`.
- Watermark model: `struct dce8_wm_params` plus `dce_v8_0_*bandwidth*` and `dce_v8_0_latency_watermark()`.

Dependencies:
- Heavy use of DRM core/helper APIs, EDID parsing, HDMI AVI infoframe helpers.
- AMDGPU subsystems: ATOMBIOS encoder/CRTC helpers, BO pinning/reservation, IRQ framework, DPM clocks, connector helpers, PLL sharing.
- Register definitions from generated `dce/gmc/oss` headers and SOC macros like `RREG32/WREG32`.

Integration role:
- This is the display backend for DCE 8.x ASICs inside `adev->mode_info` and the AMD IP block framework.
- It exposes the function tables other AMDGPU code calls for display ops, CRTC IRQs, HPD IRQs, and IP lifecycle.
- It also bridges legacy display hardware details into generic DRM objects.

Risks:
- Watermark code hardcodes `bytes_per_pixel = 4`, so bandwidth decisions do not reflect actual scanout format.
- Many ASIC-specific switches and magic offsets make extension/error review hard; unsupported ASICs fail at runtime.
- Old-style modeset/BO pinning paths manually reserve/pin/unpin VRAM and could be fragile under error paths or modern atomic assumptions.
- HDMI/audio code depends on connector lookup and EDID-derived data at mode-set time; missing connector/EDID paths log and bail.
- `dce_v8_0_disable_dce()` and low-level register programming assume display engine presence and exact register semantics.

Study notes:
- Read in layers: IP lifecycle/init, DRM CRTC flow, encoder/audio flow, then IRQ handling.
- The most reusable mental model is “CRTC offset + ATOMBIOS programming + IRQ callback”.
- The file is largely glue around hardware register programming; register tables are the key to navigation.
