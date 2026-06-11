# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nv.h

Source group: `group-001354-e87ad5337840`
Grouped report: `Docs/researches/groups/group-001354-e87ad5337840_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nv.h`
- Purpose: public header for the Navi common block.
- Important symbols: `nv_common_ip_block`, `nv_grbm_select()`, `nv_set_virt_ops()`, `cyan_skillfish_reg_base_init()`.
- Dependencies/integration: includes `nbio_v2_3.h`, tying Navi common code to the shared NBIO interface types.
- Risks/study notes: the declaration of `cyan_skillfish_reg_base_init()` is visible here but its implementation is outside this prompt; otherwise this is straightforward glue for other compilation units.
