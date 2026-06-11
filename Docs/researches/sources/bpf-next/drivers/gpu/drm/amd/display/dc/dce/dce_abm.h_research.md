# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_abm.h

Source group: `group-001389-47103085d896`
Grouped report: `Docs/researches/groups/group-001389-47103085d896_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_abm.h`
- Purpose: ABM register-list, mask/shift, and object-structure definitions spanning multiple DCE/DCN generations.
- Important symbols/configuration: `ABM_*_REG_LIST*` macros enumerate generation-specific register sets; `ABM_MASK_SH_LIST_*` macros map bitfields for each generation; `ABM_REG_FIELD_LIST(type)` defines the shared shift/mask struct layout; `struct dce_abm_registers`, `struct dce_abm_shift`, and `struct dce_abm_mask` are the hardware description tables consumed by `dce_abm.c`.
- Dependencies: includes `abm.h`; register-list macros rely on helper macros like `SR`, `SRI`, and `NBIO_SR` defined elsewhere in the display codebase.
- Integration role: this header is the ABI between generation-specific register-definition code and the generic ABM implementation object.
- Risks: macro families differ across generations, so choosing the wrong one would misdescribe hardware. `ABM_MASK_SH_LIST_DCN35(mask_sh)` reuses only `ABM_MASK_SH_LIST_DCN10_COMMON(mask_sh)`, which is narrower than some later-generation lists.
- Study notes: the header is a compact map of ABM hardware evolution. The presence of richer DCN401/DCN42 mask lists suggests later generations expose more histogram/ACE programming fields than `dce_abm.c` currently uses.
