# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_dpms.c

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_dpms.c`
- Purpose: owns stream DPMS sequencing and associated link enable/disable flows across DP, eDP, MST, HDMI/DVI, LVDS, analog, virtual, DSC, and USB4 bandwidth allocation.
- Important symbols: `link_set_dpms_on`, `link_set_dpms_off`, `enable_link_*` helpers, MST payload alloc/dealloc paths, DSC helpers (`link_set_dsc_on_stream`, `link_set_dsc_pps_packet`, `link_set_dsc_enable`), and HDMI retimer/redriver programming helpers.
- Dependencies: central orchestrator over `link_hwss`, validation helpers, DPCD/DDC/HPD/DP training/panel-replay modules, resource and clock managers, DSC/DCCG/VPG blocks, and PSP stream-config updates.
- Integration role: this is the runtime programming engine once a stream is validated and detected; it sequences physical link bring-up/tear-down and payload management.
- Risks: sequencing is delicate and highly signal-specific. The file mixes backend link control, front-end DSC programming, retimer I2C writes, and DM state updates; comments explicitly note gray-area ownership and lock-order hazards. Failure handling is asymmetric: some DP link-training failures continue, some abort.
- Study notes: useful reading order is `link_set_dpms_on/off`, then `enable_link`, then MST payload helpers, then DSC helpers. The file also exposes practical implementation details like FEC timing, AVMUTE handling, and DP2 SST payload allocation.
