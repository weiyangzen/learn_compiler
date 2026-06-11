# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn302/irq_service_dcn302.c

Source group: `group-001433-b0921a9a6665`
Grouped report: `Docs/researches/groups/group-001433-b0921a9a6665_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/irq/dcn302/irq_service_dcn302.c`
- Purpose: DCN3.0.2/Dimgrey Cavefish IRQ service with a narrower active hardware set than full DCN3.0.
- Important symbols: `to_dal_irq_source_dcn302`, `irq_source_info_dcn302`, `dmub_trace_int_entry`, table macros for HPD/PFLIP/VBLANK/VUPDATE/VLINE0.
- Dependencies: generic IRQ code, DCE110 helper layer, `dcn_3_0_0_*` headers, `dimgrey_cavefish_ip_offset.h`, DCN source IDs.
- Integration role: same service contract as other generations but with only five HPDs/PFLIPs/VBLANKs/etc. populated and the rest omitted or dummy-filled.
- Risks/study notes: formatting is inconsistent, but the bigger functional point is that the static designated initializer shape differs from nearby files, so cross-port diffing requires care; DMUB macro is defined after first use site in source order but still valid because macro expansion occurs later in preprocessing.
