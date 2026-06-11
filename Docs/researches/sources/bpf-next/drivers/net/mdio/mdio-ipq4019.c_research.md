# Research: sources/bpf-next/drivers/net/mdio/mdio-ipq4019.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-ipq4019.c`
Purpose: Qualcomm IPQ4019/IPQ5018 MDIO controller with clause 22/45 support and programmable MDC divider.

Important symbols/config: `MDIO_MODE/ADDR/DATA/CMD` registers, divider selection helpers, reset hook `ipq_mdio_reset()`, optional resource `eth_ldo_rdy`, and DT `clock-frequency`. AHB clock is assumed 100 MHz if no clock is provided.

Dependencies/integration: Platform MMIO driver with optional clock and optional second memory resource for PHY LDO readiness. Registers with `of_mdiobus_register()` and uses the bus `reset` callback to restore clock/divider state.

Risks: Divider programming only supports powers of two from 8 to 256; unsupported requested rates fail probe. Reset side effects include a 10 ms delay and optional SoC-specific LDO poke, so “reset” is broader than bus cleanup.
