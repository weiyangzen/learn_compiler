# Research: sources/bpf-next/drivers/net/mdio/mdio-hisi-femac.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-hisi-femac.c`
Purpose: HiSilicon Fast Ethernet MAC MDIO controller driver for clause 22 transactions.

Important symbols/config: Register pair `MDIO_RWCTRL`/`MDIO_RO_DATA`, completion bit `MDIO_RW_FINISH`, and polling helper `hisi_femac_mdio_wait_ready()`. Probe enables a required clock before registering the bus.

Dependencies/integration: Straightforward MMIO + clock + `of_mdiobus_register()` design, with manual `mdiobus_alloc/free`.

Risks/study notes: No clause 45 support. Clock lifetime spans the full registered bus lifetime rather than per-transaction.
