# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_dpia.h

Source group: `group-001435-59ef1317a274`
Grouped report: `Docs/researches/groups/group-001435-59ef1317a274_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_dpia.h`
- Purpose: public API for USB4 DP tunneling support.
- Important exports: `dpcd_get_tunneling_device_data()`, `dpia_query_hpd_status()`, and `link_decide_dp_tunnel_settings()`.
- Dependencies: `link_service.h` only.
- Integration role: isolates USB4/DPIA concerns from the generic DP capability and stream setup code.
- Risks/study notes: the header documents policy-level intent, but actual field semantics live in `dc_link`/DPCD unions outside this subset.
