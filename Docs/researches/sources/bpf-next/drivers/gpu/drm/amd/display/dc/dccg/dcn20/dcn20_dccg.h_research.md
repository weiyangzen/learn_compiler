# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn20/dcn20_dccg.h

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn20/dcn20_dccg.h`
- Purpose: DCN2.x DCCG register-schema header defining register lists, field-list macros, register/mask structs, and creation prototypes.
- Important symbols/config: `DCCG_REG_LIST_DCN2`, `DCCG_MASK_SH_LIST_DCN2`, `DCCG_REG_FIELD_LIST`, `struct dccg_shift`, `struct dccg_mask`, `struct dccg_registers`, `struct dcn_dccg`.
- Dependencies/integration/risk: includes `dccg.h` and feeds code-generation-style register plumbing used by all later DCCG variants. Risk is extreme macro density: small field-list mistakes would corrupt many ASIC mappings at compile time with limited local clarity.
