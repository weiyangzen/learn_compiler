# Research: sources/bpf-next/drivers/gpu/drm/bridge/cadence/cdns-mhdp8546-j721e.c

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/cadence/cdns-mhdp8546-j721e.c`
- Purpose: TI J721E wrapper glue for MHDP8546.
- Important symbols/config: wrapper register `DPTX_SRC_CFG`; `enable()` selects DPI2 on VIF_0; `disable()` writes zero to `DPTX_DSC_CFG`; exports wrapper bus flags for input sampling.
- Dependencies/integration: attached through `cdns_mhdp_platform_info` OF match data in the core driver.
- Risks/study notes: comments and register writes show only one SST topology is supported; disable path clears `DPTX_DSC_CFG` rather than `DPTX_SRC_CFG`, worth double-checking if debugging wrapper shutdown.
