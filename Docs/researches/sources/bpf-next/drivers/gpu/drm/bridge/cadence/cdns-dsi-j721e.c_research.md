# Research: sources/bpf-next/drivers/gpu/drm/bridge/cadence/cdns-dsi-j721e.c

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/cadence/cdns-dsi-j721e.c`
- Purpose: TI J721E-specific wrapper for Cadence DSI.
- Important symbols/config: wrapper registers `DSI_WRAP_*`; `cdns_dsi_j721e_init()` maps resource 1; `enable()` forces DPI0 input; `disable()` clears wrapper control.
- Dependencies/integration: plugged into generic DSI core via `dsi_ti_j721e_ops` matched from OF data.
- Risks/study notes: hardcodes the only supported DSS-to-DSI topology; no `deinit()` implementation, so teardown relies on devm and core shutdown.
