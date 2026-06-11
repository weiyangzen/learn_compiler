# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce60/irq_service_dce60.c

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dce60/irq_service_dce60.c`
- Purpose: DCE6 IRQ-service implementation for older hardware, with its own VBLANK source IDs and different register layout.
- Important symbols: local `VISLANDS30_IV_SRCID_D*_VBLANK` defines, macro-generated `irq_source_info_dce60[]`, `to_dal_irq_source_dce60`, constructor/create.
- Dependencies/integration: includes Linux slab, DCE6 register headers, reuses DCE11 dummy/vblank helpers, and maps legacy LB VBLANK registers instead of later CRTC vertical interrupt registers.
- Risks/study notes: this generation diverges more than DCE8/11/12, especially in VBLANK wiring; `vblank_irq_info_funcs_dce60` has no set/ack callbacks, so enable/ack behavior is intentionally different from later chips.
