# Research: sources/bpf-next/drivers/net/mdio/mdio-mux-bcm6368.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-mux-bcm6368.c`
Purpose: BCM6368 MDIO mux bus controller exposing internal vs external PHY access through a single bit in the command word.

Important symbols/config: `ext_phy` flag set by `bcm6368_mdiomux_switch_fn()`, raw MMIO read/write helpers, and child `reg` value directly interpreted as mux select.

Dependencies/integration: Uses generic `mdio_mux_init()` after registering a parent bus with `mdiobus_register()`.

Risks/study notes: No clause 45 support. The parent bus `phy_mask = 0x3f` is unusual and worth checking when reasoning about scan behavior.
