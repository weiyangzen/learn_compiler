# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn302.c

Source group: `group-001448-d09fea3756f6`
Grouped report: `Docs/researches/groups/group-001448-d09fea3756f6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn302.c`
Purpose: DCN3.0.2 register-table specialization. Important symbol is `dmub_srv_dcn302_regs`, built from `dimgrey_cavefish_ip_offset.h` and `dcn_3_0_0_*` headers. Integration role matches the other minimal ASIC files: provide the right register map while reusing existing service behavior. Risk/study note: there are no local runtime guards or overrides in the visible code.
