# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn21/dcn21_hubp.h

Source group: `group-001424-2f8fc7a53c29`
Grouped report: `Docs/researches/groups/group-001424-2f8fc7a53c29_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn21/dcn21_hubp.h`
- Purpose: declares DCN2.1-specific register additions for extra flip/vblank VM deadline fields and the HUBP wrapper struct.
- Important symbols/configuration: `HUBP_REG_LIST_DCN21`, `HUBP_MASK_SH_LIST_DCN21[_COMMON]`, `struct dcn21_hubp`, and prototypes for `apply_DEDCN21_142_wa_for_hostvm_deadline`, `hubp21_program_deadline`, and `hubp21_program_requestor`.
- Dependencies/integration: extends the DCN2 common register model with `FLIP_PARAMETERS_3..6`, `VBLANK_PARAMETERS_5..6`, and `VM_GROUP_SIZE`, which the C file uses for host-VM deadline handling and requestor programming.
- Risks/study notes: the struct carries `PLAT_54186_wa_chroma_addr_offset`, but the visible C file does not use it; that suggests either forward compatibility or dead state worth checking elsewhere.
