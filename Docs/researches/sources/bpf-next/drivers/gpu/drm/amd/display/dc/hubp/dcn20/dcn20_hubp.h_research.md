# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn20/dcn20_hubp.h

Source group: `group-001424-2f8fc7a53c29`
Grouped report: `Docs/researches/groups/group-001424-2f8fc7a53c29_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn20/dcn20_hubp.h`
- Purpose: defines DCN2.x register inventory and field metadata, adding DMData, flip-control2, extra TTU/flip registers, VMID programming, and later-generation extension slots on top of DCN1 base definitions.
- Important symbols/configuration: `HUBP_REG_LIST_DCN2_COMMON`, `HUBP_REG_LIST_DCN20`, `HUBP_MASK_SH_LIST_DCN20`, `DCN2_HUBP_REG_COMMON_VARIABLE_LIST`, `DCN401_HUBP_REG_COMMON_VARIABLE_LIST`, `DCN2_HUBP_REG_FIELD_VARIABLE_LIST`, and `struct dcn20_hubp`.
- Dependencies/integration: includes `../dcn10/dcn10_hubp.h` and deliberately layers register-field supersets so DCN2/2.1/3.x/4.x can share one register-struct family (`dcn_hubp2_registers`, shift, mask).
- Risks/study notes: this header is effectively the compatibility spine for several generations, so small field-list changes can affect unrelated ASICs; the common-variable lists include many registers not used by `dcn20_hubp.c` itself but consumed by newer implementations.
