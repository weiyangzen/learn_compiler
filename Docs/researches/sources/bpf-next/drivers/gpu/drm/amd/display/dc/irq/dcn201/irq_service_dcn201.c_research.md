# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn201/irq_service_dcn201.c

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn201/irq_service_dcn201.c`
- Purpose: DCN2.0.1/Cyan Skillfish IRQ service with a reduced source map compared with full DCN2.0.
- Important symbols: `to_dal_irq_source_dcn201`, `irq_source_info_dcn201`, `vupdate_no_lock_int_entry`, `dal_irq_service_dcn201_create`.
- Dependencies: same generic IRQ layer and DCE110 HPD helpers, but register headers come from `dcn_2_0_1_*` and `cyan_skillfish_ip_offset.h`; source IDs remain from `irqsrcs_dcn_1_0.h`.
- Integration role: defines only the active subset for this ASIC variant: 2 HPDs, 2 HPD RX, 2 VBLANK/VUPDATE/VLINE0, 4 PFLIPs, and extensive dummy padding to preserve global enum index positions.
- Risks/study notes: `vupdate_int_entry` exists but is unused, suggesting older/non-no-lock handling was left in place; there are two `#define BASE(seg)` definitions back-to-back, functionally equivalent but a maintenance smell.
