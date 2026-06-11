# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/common.h

Source group: `group-002427-458f57d99f2a`
Grouped report: `Docs/researches/groups/group-002427-458f57d99f2a_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/common.h`
Core shared header for the legacy Chelsio T1/T2 driver family. It defines driver identity, board/chip enums, adapter/port/parameter structures, and many subsystem entry points.

Important symbols/configuration: `adapter`, `adapter_params`, `port_info`, `board_info`, `link_config`, `sge_params`, `tp_params`, `mc5_params`; capability macros like `SUPPORTED_PAUSE`, `SUPPORTED_LOOPBACK`; chip helpers `t1_is_T1B()`, `is_T2()`, `vlan_tso_capable()`; many externs for TPI, interrupt, board, EEPROM, and link-management routines.

Dependencies/integration: includes PCI/netdev/ethtool/MDIO/CRC32 primitives and is the common type foundation for the T1 driver’s MAC/PHY/SGE/TP code. `cphy.h` builds directly on these types.

Risks: this is older-style driver infrastructure with many global-ish conventions, bitmask capabilities, and direct MMIO assumptions; structure layout is central across the subtree, so accidental changes would ripple widely.

Study notes: start here when learning `cxgb`: it names the major hardware blocks (`sge`, `espi`, `tp`), the board taxonomy, and the per-port linkage between netdev, MAC, and PHY objects.
