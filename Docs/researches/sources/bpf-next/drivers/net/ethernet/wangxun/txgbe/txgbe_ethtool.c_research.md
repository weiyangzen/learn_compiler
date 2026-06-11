# Research: sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_ethtool.c

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_ethtool.c`
- TXGBE-specific ethtool layer. It extends common ethtool support with TXGBE link-mode reporting, flow-director rule management, module EEPROM reads, and ring resize.
- Key logic: `txgbe_get_link_ksettings`, `txgbe_set_ringparam`, `txgbe_get_rxnfc`/`txgbe_set_rxnfc`, and FDIR rule translation helpers between ethtool flow specs and internal ATR filters.
- Depends on `txgbe_fdir.c` for actual hardware programming, `txgbe_aml.c` for module EEPROM reads, and common `wx_ethtool` helpers for most generic ops.
- Risks/study notes: perfect filters support only one global mask per port; rule actions can target queues or drop; live ring resize omits explicit `wx_configure` after `txgbe_down` because `txgbe_up` internally calls it.
