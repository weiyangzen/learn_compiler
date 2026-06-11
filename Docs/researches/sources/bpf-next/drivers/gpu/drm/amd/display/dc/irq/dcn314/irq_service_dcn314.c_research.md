# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn314/irq_service_dcn314.c

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn314/irq_service_dcn314.c`
- Purpose: DCN3.1.4 IRQ service, structurally very close to DCN3.1 with explicit local base-segment constant definition.
- Important symbols: `DCN_BASE__INST0_SEG2`, `to_dal_irq_source_dcn314`, `irq_source_info_dcn314`, `dmub_outbox_int_entry`.
- Dependencies: generic IRQ service, DCE110 helpers, `dcn_3_1_4_*` headers, DCN source ID definitions.
- Integration role: same factory/table pattern as other ASICs; `irq_service->info` points at the static table after generic construction.
- Risks/study notes: file hardcodes `DCN_BASE__INST0_SEG2` locally instead of taking it from an offset header, so future register layout changes would require manual sync.
