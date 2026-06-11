# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/hw_shared.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/hw_shared.h`
- Purpose: shared hardware-facing constants, enums, and data layouts reused across AMD display pipeline blocks.
- Important symbols: topology limits (`MAX_PIPES`, `MAX_LINKS`, encoder counts), gamma/PWL structs (`gamma_curve`, `curve_points`, `pwl_params`), tetrahedral LUT containers (`tetrahedral_*`, `tetrahedral_params`), color/degamma/regamma enums, test-pattern enums, and `audio_cea_channels`.
- Dependencies/integration: includes `os_types.h`, `fixed31_32.h`, `dc_hw_types.h`; many later headers consume these limits and color/LUT types.
- Risks/study notes: several arrays are hardware-sized and easy to overrun if callers ignore fixed maxima; unions in LUT/PWL structs mean mode flags must stay consistent with active payload; audio speaker mapping bitfields are compact but hardware-semantic and error-prone.
