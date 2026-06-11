# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atombios_encoders.h

Source group: `group-001334-3942479ac4b8`
Grouped report: `Docs/researches/groups/group-001334-3942479ac4b8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atombios_encoders.h`
- Purpose: public prototypes for the ATOMBIOS encoder helper layer implemented in `atombios_encoders.c`.
- Important symbols/configuration: exposes backlight helpers, mode fixup, DIG transmitter/encoder setup, DPMS, CRTC source selection, DAC/DIG detect, BIOS scratch updates, and LVDS/DIG private-info constructors.
- Dependencies: depends on core AMDGPU types such as `struct amdgpu_device`, `struct amdgpu_encoder`, and DRM encoder/connector types from included headers elsewhere.
- Integration role: lets display pipeline code call encoder helpers without exposing the versioned table-marshalling internals.
- Risks: header is prototype-only, so correctness depends on external struct definitions staying aligned with implementation assumptions.
- Study notes: use this file as the API map for the much larger `.c` implementation.
