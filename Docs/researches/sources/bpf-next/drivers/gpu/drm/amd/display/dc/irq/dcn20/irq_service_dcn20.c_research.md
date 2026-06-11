# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn20/irq_service_dcn20.c

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn20/irq_service_dcn20.c`
- Purpose: DCN2.0 IRQ backend that maps hardware interrupt `src_id`/`ext_id` pairs into `enum dc_irq_source` values and supplies a per-source register programming table.
- Important symbols: `to_dal_irq_source_dcn20`, `irq_source_info_dcn20`, `IRQ_REG_ENTRY`, `hpd_int_entry`, `vblank_int_entry`, `dal_irq_service_dcn20_create`.
- Dependencies: generic service code from `irq_service.c`, legacy helpers from `dce110/irq_service_dce110.h` (`hpd0_ack`, dummy handlers), and register offset/mask headers for DCN 2.0 plus `irqsrcs_dcn_1_0.h`.
- Integration role: instantiated by higher-level display init, then used by generic `dal_irq_service_set/ack/to_irq_source`; the static table defines enable/ack/status registers for HPD, HPD RX, page-flip, VUPDATE, VBLANK, and VLINE0.
- Risks/study notes: many entries intentionally use dummy handlers, so enabling unsupported sources will warn/assert in generic code; HPD uses `ext_id` fan-out because one `src_id` covers both plug and RX interrupts; macro-heavy register construction means enum ordering in `irq_types.h` must stay aligned with the designated initializers.
