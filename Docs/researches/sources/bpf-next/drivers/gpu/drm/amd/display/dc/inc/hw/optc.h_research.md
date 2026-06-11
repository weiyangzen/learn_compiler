# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/optc.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/optc.h`
- Purpose: concrete DCN OPTC/OTG structure plus exported `optc1_*` helpers for timing-generator operations.
- Important symbols: `struct optc` extends `timing_generator` with register tables, timing limits, offsets, original timing cache, and signal/max-frame metadata; function declarations cover timing validation/programming, interrupts, blanking, stereo, CRC, and DSC-related helpers.
- Dependencies/integration: includes `timing_generator.h`; concrete implementations back the generic TG vtable used across resource and IRQ code.
- Risks/study notes: this file mixes structure definition with one generation’s helper prototypes, so version-specific behavior is centralized here; many fields are hardware minima/maxima that likely gate validation before programming.
