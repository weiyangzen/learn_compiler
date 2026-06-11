# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn30/dcn30_optc.h

Source group: `group-001438-808a52c61547`
Grouped report: `Docs/researches/groups/group-001438-808a52c61547_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn30/dcn30_optc.h`
- Purpose: DCN3.x OPTC register/mask extension header covering new lock windows, out mux, extended blank-color fields, DRR trigger controls, 4-segment ODM, and pending-status fields.
- Important symbols: `OPTC_COMMON_REG_LIST_DCN3_BASE`, `OPTC_COMMON_REG_LIST_DCN3_0`, `OPTC_COMMON_MASK_SH_LIST_DCN3_BASE`, `OPTC_COMMON_MASK_SH_LIST_DCN3_0`, `OPTC_COMMON_MASK_SH_LIST_DCN30`; prototypes for all `optc3_*` helpers.
- Dependencies: includes `dcn20/dcn20_optc.h`.
- Integration role: broadens the shared schema for DCN3-class timing generators and serves as the register contract for `dcn30_optc.c`.
- Risks: placeholder hooks like `V_TOTAL_REGS_DCN30_SRI` / `DCN30_VTOTAL_REGS_SF` indicate later variants can inject extra fields, which increases macro indirection and maintenance cost. Mask lists are large enough that duplicate or wrong field mappings are easy to introduce.
- Study notes: this header is where DCN3 visibly generalizes previous two-input ODM assumptions into up to four source segments.
