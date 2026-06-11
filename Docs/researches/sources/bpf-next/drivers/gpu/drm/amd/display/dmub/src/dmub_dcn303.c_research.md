# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn303.c

Source group: `group-001448-d09fea3756f6`
Grouped report: `Docs/researches/groups/group-001448-d09fea3756f6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn303.c`
Purpose: DCN3.0.3 register-table specialization, structurally identical to the other thin ASIC variants. Visible content is `dmub_srv_dcn303_regs`, parameterized by `dcn_3_0_3_*` and `sienna_cichlid_*` headers. Integration role is still register remapping for the generic DMUB service. Risk/study note: same behavioral caveat as 301/302; only the register map differs in this subset.
