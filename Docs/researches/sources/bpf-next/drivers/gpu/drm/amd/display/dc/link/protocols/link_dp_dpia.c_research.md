# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_dpia.c

Source group: `group-001435-59ef1317a274`
Grouped report: `Docs/researches/groups/group-001435-59ef1317a274_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_dpia.c`
- Purpose: USB4/DPIA-specific DPCD capability discovery and HPD querying.
- Important symbols: `dpcd_get_tunneling_device_data()` reads tunneling capability, adapter info, bandwidth-allocation support, and router topology; `dpia_query_hpd_status()` asks DMUB for HPD state; `link_decide_dp_tunnel_settings()` maps link state into per-stream tunnel settings.
- Dependencies: DPCD helpers, DMUB command transport, `dm_helpers`, link training headers, and USB4-related DPCD definitions.
- Integration role: fills `link->dpcd_caps.usb4_dp_tun_info` and converts that state into tunnel/bandwidth-allocation policy used by capability detection, IRQ handling, and validation.
- Risks/study notes: DPCD addresses are locally defined because upstream helpers lacked them; the function partially succeeds by updating some fields before later reads fail, so callers must trust the returned `dc_status`.
