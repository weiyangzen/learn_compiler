# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce110/irq_service_dce110.c

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce110/irq_service_dce110.c`
- Purpose: DCE11 IRQ-service implementation with source tables, HPD ack logic, vblank enable behavior, and IV source-to-DC IRQ translation.
- Important symbols: `hpd_ack`, dummy/vblank helpers, macro-generated `irq_source_info_dce110[]`, `to_dal_irq_source_dce110`, `dce110_vblank_set`, and constructor/create routines.
- Dependencies/integration: uses `dm_services`, logger, DCE11 register headers, IV source ID headers, DC current-state access, and generic `dal_irq_service_*` helpers.
- Risks/study notes: `dce110_vblank_set` derives pipe index from IRQ enum and indexes `current_state->res_ctx.pipe_ctx`, so enum layout and `MAX_PIPES` must stay consistent; HPD ack flips interrupt polarity based on sensed state, which is subtle and hardware-specific.
