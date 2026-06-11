# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn303/irq_service_dcn303.c

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn303/irq_service_dcn303.c`
- Purpose: compact DCN3.0.3 IRQ service for a 2-pipe/2-HPD configuration.
- Important symbols: `to_dal_irq_source_dcn303`, `irq_source_info_dcn303`, HPD/PFLIP/VUPDATE/VBLANK/VLINE0 entry macros.
- Dependencies: generic IRQ layer, DCE110 helper layer, `dcn_3_0_3_*` register metadata, `sienna_cichlid_ip_offset.h`, DCN source ID definitions.
- Integration role: supports a much smaller table footprint while preserving DAL source numbering through explicit dummy entries.
- Risks/study notes: only two HPDs, two flips, and two timing generators are wired; callers that assume six display pipes must rely on enum/table entries, not decode-switch size alone.
