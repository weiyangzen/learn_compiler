# Research: sources/bpf-next/drivers/gpu/drm/bridge/cadence/cdns-dsi-j721e.h

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/cadence/cdns-dsi-j721e.h`
- Purpose: declaration shim exposing J721E DSI platform ops.
- Important symbols/config: `extern const struct cdns_dsi_platform_ops dsi_ti_j721e_ops;`
- Dependencies/integration: includes `cdns-dsi-core.h`; used only when the J721E config is enabled.
- Risks/study notes: thin header; most behavior lives in wrapper `.c` and generic core.
