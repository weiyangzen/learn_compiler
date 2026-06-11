# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi_common.c

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi_common.c`
Small shared HDMI helpers for DT lane parsing and ACR `N`/`CTS` computation. `hdmi_parse_lanes_of()` reads the endpoint `lanes` property or applies an identity mapping; `hdmi_compute_acr()` derives HDMI audio clock regeneration values from pixel clock and sample rate with a stubbed deep-color assumption of `100`. Depends on OF helpers, `hdmi_phy_parse_lanes()`, and shared HDMI types; it is reused by HDMI variants. Risk/study note: deep-color handling is explicitly incomplete, so computed CTS/N are only as correct as the fixed `deep_color` placeholder.
