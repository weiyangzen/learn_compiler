# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/ethtool.c

Source group: `group-002827-05e49c8a4f3f`
Grouped report: `Docs/researches/groups/group-002827-05e49c8a4f3f_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/ethtool.c`
- Purpose: minimal ethtool WoL interface for the driver.
- Important symbols/config:
  - `mwifiex_ethtool_get_wol()` maps adapter host-sleep condition bits to `WAKE_*`.
  - `mwifiex_ethtool_set_wol()` converts `ethtool_wolinfo.wolopts` back into `adapter->hs_cfg.conditions`.
  - Exported ops table: `mwifiex_ethtool_ops`.
- Dependencies visible here: depends on `main.h` for `mwifiex_private`, `hs_cfg`, and `HS_CFG_COND_*` constants.
- Integration role:
  - Provides standard netdevice ethtool hook used in `cfg80211.c` when creating virtual netdevices (`dev->ethtool_ops = &mwifiex_ethtool_ops`).
  - Only stages WoL policy in driver state; actual firmware programming occurs through other host-sleep paths.
- Risks:
  - `set_wol` validates only supported option bits and does not itself push configuration to firmware, so persistence/effect timing depends on later host-sleep flows.
  - `WAKE_PHY` is reused for `HS_CFG_COND_MAC_EVENT`, which is semantically broader than strict PHY wake.
- Study notes:
  - Small but useful for understanding how user-space WoL settings feed into the broader host-sleep machinery in `cmdevt.c` and `debugfs.c`.
