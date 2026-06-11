# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp.h

Source group: `group-001419-8d725c0d9c85`
Grouped report: `Docs/researches/groups/group-001419-8d725c0d9c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp.h`
- Purpose: DCN3.0 register catalog and type definitions for DPP register addresses, shifts, masks, runtime object layout, and public function declarations.
- Important symbols: `TO_DCN30_DPP`, `DPP_REG_LIST_DCN30*`, `DPP_REG_FIELD_LIST_DCN3`, `struct dcn3_dpp_registers`, `struct dcn3_dpp_shift`, `struct dcn3_dpp_mask`, `struct dcn3_dpp`.
- Dependencies: extends `dcn20/dcn20_dpp.h` macros and types; the `.c` files depend on these macro-expanded register members matching hardware tables.
- Integration role: this is the ABI layer between per-generation register tables and generic `REG/REG_GET/REG_SET` programming code.
- Risks: visible duplication in macro lists (`CM_GAMCOR_LUT_INDEX`, `CURSOR_CONTROL`) suggests maintenance fragility; prototypes mix `CM` and `cm` naming; end comment guard name does not match the macro exactly.
- Study notes: most DCN3 additions are color-management related: gamcor, blend gamma, shaper/3DLUT power fields, post-CSC, and cursor/format-control fields.
