# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn21.h

Source group: `group-001448-d09fea3756f6`
Grouped report: `Docs/researches/groups/group-001448-d09fea3756f6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn21.h`
Purpose: thin declaration wrapper for the DCN2.1 register table. It inherits all common definitions from `dmub_dcn20.h` and only exports `extern const struct dmub_srv_common_regs dmub_srv_dcn21_regs;`. Integration role is minimal and purely compile/link facing. Risk/study note: the visible design implies DCN2.1 is treated as register-compatible with the DCN2.0 helper surface.
