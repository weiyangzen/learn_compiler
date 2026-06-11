# Research: sources/bpf-next/drivers/net/ethernet/ti/cpsw_ethtool.c

Source group: `group-002666-ff34af773877`
Grouped report: `Docs/researches/groups/group-002666-ff34af773877_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw_ethtool.c`
- Shared ethtool implementation for both legacy and switchdev drivers, handling stats exposure, interrupt coalescing, pause/WOL/link settings, register dump, queue/channel reconfiguration, ring sizing, and timestamp capability reporting.
- Important symbols: stats descriptor tables `cpsw_gstrings_stats` and `cpsw_gstrings_ch_stats`; `cpsw_set_coalesce`; `cpsw_get_ethtool_stats`; `cpsw_set_channels_common`; `cpsw_set_ringparam`; `cpsw_get_ts_info`. Dependencies are `cpsw_priv`, CPDMA stats APIs, CPTS, PHY helpers, and runtime PM.
- Integration/risk notes: channel/ring reconfiguration temporarily suspends datapath and can close devices on failure via `cpsw_fail()`, so it is operationally invasive. Coalescing math clamps user input to hardware pacing limits and programs both RX and TX pacing together.
