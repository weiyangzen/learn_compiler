# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_mem_input.h

Source group: `group-001391-3c7e0459a6bb`
Grouped report: `Docs/researches/groups/group-001391-3c7e0459a6bb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_mem_input.h`
- Purpose: register lists, field lists, and object layout for DCE memory input blocks.
- Important symbols: `MI_DCE*_REG_LIST` macros, `MI_*_MASK_SH_LIST` macros, `MI_REG_FIELD_LIST(type)`, and structs `dce_mem_input_registers`, `dce_mem_input_shift`, `dce_mem_input_mask`, `dce_mem_input`, `dce_mem_input_wa`.
- Dependencies/integration: depends on `dc_hw_types.h` and `mem_input.h`; provides the register-address and mask/shift inventory consumed by `dce_mem_input.c`.
- Risks/study notes: this header mixes compile-time generation gating (`CONFIG_DRM_AMD_DC_SI`) with runtime feature probing via mask presence. `wa.single_head_rdreq_dmif_limit` shows that per-ASIC workarounds are expected to be injected through the object, not hardcoded into the implementation.
