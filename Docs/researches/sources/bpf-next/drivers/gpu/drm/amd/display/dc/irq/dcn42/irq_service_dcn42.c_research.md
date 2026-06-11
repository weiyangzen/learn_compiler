# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
- Purpose: DCN4.2 IRQ service, very similar to DCN4.1 but with clearer table comments and a different allocator call.
- Important symbols: `to_dal_irq_source_dcn42`, `irq_source_info_dcn42`, `dmub_outbox_int_entry`, `dal_irq_service_dcn42_create`.
- Dependencies: generic IRQ code, DCE110 HPD helpers, `dcn_4_2_0_*` register headers, DCN source IDs.
- Integration role: static table-backed service for four HPD/RX/PFLIP pipelines and VBLANK/VUPDATE/VLINE0/1/2 support.
- Risks/study notes: constructor uses `kzalloc(sizeof(*irq_service), GFP_KERNEL)` instead of the `kzalloc_obj(*irq_service)` macro used elsewhere; header includes DCE110 service header instead of `../irq_service.h`, so its public dependency surface is broader.
