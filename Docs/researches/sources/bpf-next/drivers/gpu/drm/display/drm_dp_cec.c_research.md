# Research: sources/bpf-next/drivers/gpu/drm/display/drm_dp_cec.c

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/display/drm_dp_cec.c`
- Purpose: helper support for CEC tunneling over DisplayPort AUX, including adapter creation, IRQ handling, EDID/HPD-driven lifecycle, and CEC adapter ops.
- Important symbols/config: module param `drm_dp_cec_unregister_delay` debounces unregister after HPD loss; adapter ops implement enable/logical-address/transmit/monitor-all/status using DPCD registers; `drm_dp_cec_irq()` handles DP CEC IRQs; `drm_dp_cec_attach()`/`unset_edid()` create/update/invalidate/unregister the CEC adapter based on capability and EDID presence.
- Dependencies/integration/risk/study notes: depends on media CEC core, DP DPCD helpers, connector metadata, delayed work; integration role is optional DP-to-HDMI/branch-device helper used by connectors with AUX; risks are hardware variability called out in comments, especially many adapters advertising tunneling but not wiring the CEC pin, plus no MST support.
