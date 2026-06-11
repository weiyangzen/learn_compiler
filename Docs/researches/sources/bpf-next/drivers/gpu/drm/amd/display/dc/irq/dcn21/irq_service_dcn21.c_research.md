# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn21/irq_service_dcn21.c

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn21/irq_service_dcn21.c`
- Purpose: DCN2.1/Renoir IRQ service, extending prior mappings with DMUB outbox support.
- Important symbols: `to_dal_irq_source_dcn21`, `dmub_outbox_int_entry`, `IRQ_REG_ENTRY_DMUB`, `irq_source_info_dcn21`.
- Dependencies: generic IRQ layer, DCE110 HPD ACK helper, DCN 2.1 register headers, Renoir IP offsets, DCN 1.0 source IDs.
- Integration role: provides the normal per-source register table plus a DMUB-specific entry using `SRI_DMUB` and `DMCUB_INTERRUPT_*` registers; generic service logic then handles set/ack.
- Risks/study notes: `DC_IRQ_SOURCE_DMCUB_OUTBOX` is handled here but not in older variants, so any common caller must gate by service table support; HPD entries only cover five ports in the static table even though the decode switch handles six.
