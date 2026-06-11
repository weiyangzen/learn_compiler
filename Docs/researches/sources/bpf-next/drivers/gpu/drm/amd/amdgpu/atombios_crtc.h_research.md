# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atombios_crtc.h

Source group: `group-001333-1ecd298d0a0d`
Grouped report: `Docs/researches/groups/group-001333-1ecd298d0a0d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atombios_crtc.h`
- Public header for the ATOM-based CRTC helper layer.
- Declares firmware-backed setup functions for overscan, scaler, blanking, power gating, DTD timing, DCE clocks, PLL programming, and PLL preparation.
- Integration role: lets higher display code call the ATOM-backed implementation without embedding table details.
