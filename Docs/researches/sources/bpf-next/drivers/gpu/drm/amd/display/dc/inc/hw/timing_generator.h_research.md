# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/timing_generator.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/timing_generator.h`
- Purpose: generic timing-generator type system and vtable for OTG/CRTC control.
- Important symbols: timing/position structs, DRR/long-vtotal parameters, stereo flags, CRC types/params, `dcn_otg_state`, `dcn_optc_reg_state`, `timing_generator`, and `timing_generator_funcs`.
- Dependencies/integration: only includes `hw_shared.h` directly, but references many DC timing/color/link enums and structs defined elsewhere; this is the core abstraction used by OPP, resource, and IRQ layers.
- Risks/study notes: the vtable is large and spans enable/disable, sync, DRR, ODM, CRC, DSC, and trigger control, so per-generation implementations can diverge subtly; several APIs expose double-buffer/update-lock timing, a common source of state bugs.
