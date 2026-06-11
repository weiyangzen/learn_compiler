# Research: sources/bpf-next/drivers/net/mdio/mdio-aspeed.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-aspeed.c`
Purpose: ASPEED AST2600 standalone MDIO controller driver with clause 22/45 support.

Important symbols/config: Transaction encoder `aspeed_mdio_op()`, data poller `aspeed_mdio_get_data()`, control/data register field definitions, and reset control usage. Includes a read-after-write dummy read workaround to flush stale controller state.

Dependencies/integration: Standard platform MMIO/ioremap driver using `of_mdiobus_register()`. Exposes both `read_c45` and `write_c45`.

Risks/study notes: The stale-data workaround is non-obvious but central. The probe deasserts reset and remove reasserts it, so suspend-like semantics are encoded in lifecycle rather than PM ops.
