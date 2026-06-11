# Research: sources/bpf-next/drivers/net/mdio/mdio-pic64hpsc.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-pic64hpsc.c`
Purpose: Microchip PIC64-HPSC/HX MDIO controller driver with clause 22 support and programmable prescaler.

Important symbols/config: `MDIO_TRIGGER_BIT`, read-status `MDIO_READOK_BIT`, prescaler register, and TA/error handling in `pic64hpsc_mdio_c22_read()`. DT `clock-frequency` defaults to 2.5 MHz.

Dependencies/integration: Uses enabled clock rate to compute `div = ceil(rate / (2*bus_freq)) - 1`, then registers via `devm_of_mdiobus_register()`.

Risks: `MDIO_READOK_BIT` interpretation is inverted hardware-specific TA semantics, and the driver suppresses that check when `phy_ignore_ta_mask` says so. Clause 22 only.
