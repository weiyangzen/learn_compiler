# Research: sources/bpf-next/drivers/net/ethernet/atheros/alx/ethtool.c

Source group: `group-002395-eb3be5e59b59`
Grouped report: `Docs/researches/groups/group-002395-eb3be5e59b59_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/alx/ethtool.c`
- Purpose: ethtool implementation for ALX link settings, pause configuration, stats, and message level.
- Important symbols: `alx_gstrings_stats`, `ALX_NUM_STATS`, `alx_get/set_link_ksettings()`, `alx_get/set_pauseparam()`, `alx_get_ethtool_stats()`, and `alx_ethtool_ops`.
- Dependencies: `hw.h` for advertising/flow-control helpers and hardware stats, plus standard ethtool conversion helpers.
- Integration role: translates between user-facing ethtool APIs and the driver’s `hw->adv_cfg`, `hw->flowctrl`, and `struct alx_hw_stats`.
- Risks/study notes: stats string order must stay exactly aligned with `struct alx_hw_stats`; pause changes can trigger PHY renegotiation or MAC-only updates depending on current advertisement state, so `hw->adv_cfg` consistency matters.
