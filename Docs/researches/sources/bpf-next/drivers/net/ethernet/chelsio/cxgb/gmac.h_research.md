# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/gmac.h

Source group: `group-002428-b570d4b0184f`
Grouped report: `Docs/researches/groups/group-002428-b570d4b0184f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/gmac.h`
- Purpose: defines the generic MAC abstraction used by the driver to hide PM3393/VSC7326-specific implementations behind a common interface.
- Important symbols/configuration: `struct cmac_statistics` is the canonical stats layout surfaced to netdev/ethtool; `struct cmac_ops` defines reset/interrupt/link/MTU/rx-mode/stats/MAC-address hooks; `struct cmac` carries instance state; `struct gmac` is the factory/reset wrapper with `stats_update_period`.
- Dependencies/integration: `cxgb2.c` calls only through `cmac_ops`, and concrete MAC implementations like `pm3393.c` populate these hooks; the exported `t1_pm3393_ops` and `t1_vsc7326_ops` select implementations elsewhere.
- Risks/study notes: callers must defensively check optional ops such as `set_mtu` and `macaddress_set`; the stats field names are effectively part of user-visible ethtool behavior because `cxgb2.c` maps them directly.
