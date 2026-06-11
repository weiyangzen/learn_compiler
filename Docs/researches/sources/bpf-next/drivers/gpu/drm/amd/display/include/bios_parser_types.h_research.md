# Research: sources/bpf-next/drivers/gpu/drm/amd/display/include/bios_parser_types.h

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/bios_parser_types.h`
- Purpose: large type/enum vocabulary for BIOS table execution and display-engine bring-up.
- Important symbols/configuration: defines result codes, encoder/transmitter/external-encoder/pipe control actions, timing and pixel-clock programming structs, spread-spectrum parameters, connector/encoder capability bitfields, and board-specific latency info.
- Dependencies/integration/risk/study notes: depends on many display include types (`engine_id`, `transmitter`, `signal_type`, `graphics_object_id`, etc.); it is schema-heavy and likely shared widely across BIOS and clock code. Risks are classic firmware-ABI ones: many structs encode units and bitfields expected by VBIOS command tables, so layout and semantic drift would be costly.
