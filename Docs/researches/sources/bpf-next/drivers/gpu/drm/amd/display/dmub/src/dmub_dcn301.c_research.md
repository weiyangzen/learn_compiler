# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c

Source group: `group-001448-d09fea3756f6`
Grouped report: `Docs/researches/groups/group-001448-d09fea3756f6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c`
Purpose: DCN3.0.1 register-table specialization only. The sole visible artifact is `dmub_srv_dcn301_regs`, generated from `dcn_3_0_1_*` and `vangogh_*` headers. Integration role is register remapping for another ASIC family while preserving the common DMUB service model. Risk/study note: with no behavioral code here, correctness depends on shared higher-level logic being valid for this ASIC.
