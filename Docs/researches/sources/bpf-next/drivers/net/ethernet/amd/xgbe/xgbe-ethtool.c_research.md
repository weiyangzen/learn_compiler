# Research: sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-ethtool.c

Source group: `group-002389-366a1cd61207`
Grouped report: `Docs/researches/groups/group-002389-366a1cd61207_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-ethtool.c`
- Purpose: implements the driver’s `ethtool_ops`, exposing stats, link settings, pause/coalesce/ring/channel tuning, RSS, timestamping capabilities, module EEPROM info, and self-tests to userspace.
- Important symbols: `xgbe_gstring_stats` maps ethtool stat names to offsets inside `struct xgbe_prv_data`; `xgbe_ethtool_ops` is the exported dispatch table; helpers like `xgbe_set_link_ksettings`, `xgbe_set_coalesce`, `xgbe_set_ringparam`, and `xgbe_set_channels` enforce runtime policy.
- Dependencies/config: relies on `pdata->hw_if`, `pdata->phy_if`, `pdata->ext_stats`, RSS state (`rss_key`, `rss_table`), PTP presence (`ptp_clock`), and self-test hooks from `xgbe-selftest.c`. Uses ethtool link-mode macros (`XGBE_SET_ADV`, `XGBE_LM_COPY`) heavily.
- Integration role: this is the userspace control surface for many lower layers. Successful `set_*` calls feed directly into PHY autoneg reconfiguration, DMA interrupt coalescing, RSS programming, and device restarts (`xgbe_restart_dev`, `xgbe_full_restart_dev`).
- Risks: stats reading assumes mapped offsets are `u64`-readable from `pdata`; invalid struct layout changes would silently corrupt output. Several setters restart or reconfigure live hardware, so race handling depends on deeper driver code. `tx_usecs` is forced nonzero and rounded to jiffy granularity, which may surprise callers but is surfaced via `extack`.
- Study notes: channel accounting distinguishes combined vs rx-only/tx-only queues; ring sizes are rounded down to powers of two; advertised pause bits are encoded via `Pause`/`Asym_Pause` toggling rather than direct boolean assignment.
