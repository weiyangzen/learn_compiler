# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atombios_crtc.c

Source group: `group-001333-1ecd298d0a0d`
Grouped report: `Docs/researches/groups/group-001333-1ecd298d0a0d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atombios_crtc.c`
- Wraps ATOM command tables for CRTC/display programming: overscan, scaler mode, lock/blank/enable/powergate, DTD timing, display-engine clocks, PLL adjustment, and spread-spectrum handling.
- Key functions are `amdgpu_atombios_crtc_overscan_setup()`, `..._set_dtd_timing()`, `..._adjust_pll()`, `..._program_pll()`, `..._prepare_pll()`, and `..._set_pll()`. Dependencies include DRM CRTC/mode structs, encoder/connector private AMDGPU types, ATOM command-table argument structs, `amdgpu_pll_compute()`, and various atombios helper functions.
- Integration role: legacy display modeset path that translates DRM state into firmware table invocations. Risks/study notes: table-version branching is extensive and unknown revisions hard-fail; HDMI deep-color handling has comments about mismatched ATOM defines; the programming flow is multi-stage and stateful, so `prepare_pll()` and `set_pll()` should be studied together.
