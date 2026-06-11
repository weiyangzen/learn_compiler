# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn10/dcn10_hubp.h

Source group: `group-001424-2f8fc7a53c29`
Grouped report: `Docs/researches/groups/group-001424-2f8fc7a53c29_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn10/dcn10_hubp.h`
- Purpose: declares the DCN1.0 HUBP object model plus the large register/mask/shift macro layer that lets generic C code address per-instance hardware blocks.
- Important symbols/configuration: `HUBP_REG_LIST_DCN10`, `HUBP_COMMON_REG_VARIABLE_LIST`, `HUBP_MASK_SH_LIST_DCN10`, `DCN_HUBP_REG_FIELD_LIST`, `struct dcn_mi_registers`, `struct dcn_mi_shift`, `struct dcn_mi_mask`, `struct dcn_hubp_state`, and `struct dcn10_hubp`.
- Dependencies/integration: includes `hubp.h` and depends on external `SRI`/`SR` register-address macros plus many shared enum/struct definitions referenced by the function prototypes. The header is the ABI between ASIC-specific register tables and the common implementation in `dcn10_hubp.c`.
- Risks/study notes: macro volume is the main maintenance hazard; there are visible compatibility aliases/typos such as `PREFETCH_SETTINS` vs `PREFETCH_SETTINGS` and `CURSOR_SETTINS` vs `CURSOR_SETTINGS`, which explains runtime fallback checks in the C file.
