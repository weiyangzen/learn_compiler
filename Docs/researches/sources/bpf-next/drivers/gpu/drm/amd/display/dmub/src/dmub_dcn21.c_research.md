# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn21.c

Source group: `group-001448-d09fea3756f6`
Grouped report: `Docs/researches/groups/group-001448-d09fea3756f6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn21.c`
Purpose: DCN2.1 register-table specialization only. The only visible symbol is `dmub_srv_dcn21_regs`, built from the DCN2.1 offset/mask headers with the shared `DMUB_COMMON_REGS()` / `DMUB_COMMON_FIELDS()` lists. Integration role is to let higher-level code reuse DCN2.0 behavior with DCN2.1 register addresses. Risk/study note: there are no behavioral overrides here, so any DCN2.1-specific runtime differences must live outside this file.
