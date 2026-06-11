# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn401/dcn401_hubbub.h

Source group: `group-001423-680a923c5e7c`
Grouped report: `Docs/researches/groups/group-001423-680a923c5e7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn401/dcn401_hubbub.h`
- Purpose: DCN4.01 declaration header for constants, mask tables, and DCN4.01-specific APIs.
- Important symbols/configuration: defines `DCN4_01_CRB_SIZE_KB 1344`, `DCN4_01_DEFAULT_DET_SIZE 320`, `DCN4_01_CRB_SEGMENT_SIZE_KB 64`. `HUBBUB_MASK_SH_LIST_DCN4_01` maps the expanded A/B-only DCN4.01 watermark banks, watermark1/2/3 stutter registers, meta-trip registers, timeout-detection controls, HW debug bits, and raw overflow/status bits.
- Dependencies: includes `dcn32/dcn32_hubbub.h`; exposes prototypes for DCC swizzle/pixel-format helpers, segment-based DET/COMPBUF programming, arbiter programming, and construction.
- Integration role: this header defines the register access surface required by the DCN401 implementation and highlights its divergence from DCN3.x.
- Risks/study notes: the mask list exposes many low-level debug/timeout fields not used everywhere in the C file, suggesting broader hardware support than this subset currently exercises.
