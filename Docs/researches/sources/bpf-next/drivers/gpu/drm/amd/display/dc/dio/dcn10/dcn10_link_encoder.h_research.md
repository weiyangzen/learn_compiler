# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_link_encoder.h

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_link_encoder.h`
- Purpose: Declares the large DCN10 link encoder register ABI, field lists, and public helper prototypes.
- Important symbols: Register list macros (`AUX_REG_LIST`, `HPD_REG_LIST`, `LE_DCN10_REG_LIST`), massive `struct dcn10_link_enc_registers`, field-list macros for DCN10/DCN20/DCN30/DCN31/DCN35, `struct dcn10_link_encoder`, and all exported helper prototypes.
- Dependencies/integration: Central header for DCN-family link encoders; later generations reuse and extend these structs/field lists.
- Risks/study notes: This is effectively a hardware contract header. Because it aggregates multiple generation field lists into one shift/mask struct, it is easy to introduce unused or mismatched fields when extending later generations.
