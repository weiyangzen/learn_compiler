# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c`
- Purpose: DCN3.1.2/Yellow Carp IRQ service, similar to DCN2.1 but with 4-display timing coverage and DMUB outbox.
- Important symbols: `to_dal_irq_source_dcn31`, `dmub_outbox_int_entry`, `irq_source_info_dcn31`, `SRI` using `reg`-prefixed symbols instead of `mm`.
- Dependencies: generic IRQ code, DCE110 helpers, `yellow_carp_offset.h`, `dcn_3_1_2_*`, source ID header.
- Integration role: provides the register map for the display interrupt service used by generic enable/ack logic.
- Risks/study notes: only four VBLANK/VUPDATE/VLINE0 entries are backed by hardware despite the decode switch mapping six logical instances; the `SRI` macro switched naming convention (`reg...`) compared with older `mm...` generations, so register headers must match precisely.
