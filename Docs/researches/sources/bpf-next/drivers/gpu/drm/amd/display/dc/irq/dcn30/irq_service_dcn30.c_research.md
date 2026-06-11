# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn30/irq_service_dcn30.c

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn30/irq_service_dcn30.c`
- Purpose: DCN3.0 IRQ service for Sienna Cichlid-class hardware, including high-priority DMUB outbox 0 signaling.
- Important symbols: `to_dal_irq_source_dcn30`, `dmub_trace_int_entry`, `irq_source_info_dcn30`, `IRQ_REG_ENTRY_DMUB`.
- Dependencies: generic IRQ code, DCE110 helper layer, DCN 3.0 / DPCS / MMHUB / NBIO offset+mask headers, though the actual table primarily uses DCN and DMUB macros.
- Integration role: binds GPU interrupt source IDs to DAL sources and precomputes the MMIO programming data for set/ack operations.
- Risks/study notes: several included offset headers are not visibly used in this file, so they may be historical carry-over; DMUB source maps to `DC_IRQ_SOURCE_DMCUB_OUTBOX0` rather than `...OUTBOX`, which matters when comparing later generations.
