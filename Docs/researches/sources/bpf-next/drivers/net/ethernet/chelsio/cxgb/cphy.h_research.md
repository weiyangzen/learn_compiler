# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/cphy.h

Source group: `group-002427-458f57d99f2a`
Grouped report: `Docs/researches/groups/group-002427-458f57d99f2a_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb/cphy.h`
PHY abstraction layer for the Chelsio T1 driver. It wraps MDIO access and defines the operation tables for per-PHY implementations.

Important symbols/configuration: `struct mdio_ops`, `struct cphy_ops`, `struct cphy`, `struct gphy`; convenience wrappers `cphy_mdio_read()`, `cphy_mdio_write()`, `simple_mdio_read()`, `simple_mdio_write()`, and `cphy_init()`; exported PHY factories `t1_my3126_ops`, `t1_mv88e1xxx_ops`, `t1_vsc8244_ops`, `t1_mv88x201x_ops`.

Dependencies/integration: depends on `common.h` for `adapter_t`, `board_info`, and netdev context. Concrete PHY drivers plug into these ops tables, and MAC/link code in the driver uses the abstract `cphy` API.

Risks: `cphy_init()` only partially initializes MDIO fields when `mdio_ops` is present, so callers must supply coherent ops/state; asynchronous PHY work is embedded in `struct cphy`, making lifecycle ordering important.

Study notes: this header shows the intended separation of concerns: board-specific MDIO transport, per-PHY behavior, and generic driver-side link control.
