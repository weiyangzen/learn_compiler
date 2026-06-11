# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource_fpu.h

Source group: `group-001446-f2faa0a76c90`
Grouped report: `Docs/researches/groups/group-001446-f2faa0a76c90_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource_fpu.h`
- Purpose: declaration header for the FPU-only z-state helper.
- Important symbols: `dcn42_decide_zstate_support(struct dc *dc, struct dc_state *context)`.
- Dependencies: `core_types.h` for `struct dc` / `struct dc_state`.
- Integration role: keeps the FP-enabled logic split from the main resource file, matching the kernel’s FPU/non-FPU compilation pattern.
- Risks: none in the header itself beyond the usual need to keep declaration and FP build rules aligned.
- Study notes: this file is intentionally minimal; the interesting behavior is entirely in the `.c`.
