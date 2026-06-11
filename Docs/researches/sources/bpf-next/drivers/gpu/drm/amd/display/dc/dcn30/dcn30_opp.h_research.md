# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_opp.h

Source group: `group-001394-ccec15a57d7b`
Grouped report: `Docs/researches/groups/group-001394-ccec15a57d7b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_opp.h`
This header is only a thin macro wrapper that defines `OPP_REG_LIST_DCN30` as the DCN10 OPP list plus DPG and `FMT_422_CONTROL`. No constructor or field definitions are visible here, so its role is purely compile-time register-list composition for DCN3 OPP code elsewhere. Study note: it is a metadata shim, not an implementation unit.
