# Research: sources/bpf-next/drivers/net/ethernet/intel/igb/igb_ethtool.c

Source group: `group-002514-2e94854208a2`
Grouped report: `Docs/researches/groups/group-002514-2e94854208a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igb/igb_ethtool.c`
- Purpose: ethtool control plane for `igb`: link settings, EEPROM/reg dumps, self-tests, pause/coalesce/ring tuning, statistics, WoL, RSS, ntuple filters, EEE, module EEPROM access, and channel/private-flag management.
- Important symbols:
  - Stats metadata: `struct igb_stats`, `igb_gstrings_stats`, `igb_gstrings_net_stats`.
  - Self-tests: `igb_reg_test`, `igb_eeprom_test`, `igb_intr_test`, `igb_loopback_test`, `igb_link_test`, `igb_diag_test`.
  - EEPROM paths: `igb_get_eeprom`, `igb_set_eeprom`.
  - Link/flow control: `igb_get/set_link_ksettings`, `igb_get/set_pauseparam`, `igb_get/set_coalesce`.
  - RSS/NFC: `igb_get/set_rxfh`, `igb_get/set_rxfh_fields`, `igb_add_filter`, `igb_erase_filter`, `igb_get/set_rxnfc`.
  - Export table: `static const struct ethtool_ops igb_ethtool_ops`.
- Dependencies:
  - Deeply depends on `igb.h`, NVM/PHY ops, MMIO regs, and netdevice/ethtool kernel APIs.
  - Uses helper paths from elsewhere such as `igb_reset`, `igb_down/up`, `igb_setup_tx_resources`, `igb_setup_rctl`, `igb_force_mac_fc`, `igb_setup_link`.
- Integration role:
  - This is the primary user-kernel management interface for the driver.
  - Bridges high-level ethtool requests into low-level PHY/NVM/register operations.
  - Maintains software mirrors like `adapter->rss_indir_tbl`, `adapter->flags`, `adapter->nfc_filter_list`.
- Risks:
  - Many operations synchronize by spinning on `__IGB_RESETTING`; missed state transitions could deadlock admin operations.
  - EEPROM writes do read/modify/write across word boundaries and then call `hw->nvm.ops.update`; partial failure handling matters.
  - Register self-tests write live device registers; offline gating is important to avoid disrupting traffic.
  - Loopback test manipulates PHY/MAC force modes and near-end loopback registers; cleanup must run reliably.
  - Filter programming mixes multiple hardware resources (etype slots, VLAN priority queue map, MAC steering); partial-add rollback is handled but remains subtle.
- Study notes:
  - `get_regs` intentionally reads set/clear-on-read interrupt registers through non-destructive aliases (`EICS`, `ICS`).
  - RSS indirection programming differs for some MACs via a bit shift in `igb_write_rss_indir_tbl`.
  - EEE support is only exposed for newer copper parts and has special casing for i354.
