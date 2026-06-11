# Research: sources/bpf-next/drivers/net/mdio/mdio-gpio.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-gpio.c`
Purpose: GPIO-backed MDIO bus driver built on the generic bitbang library.

Important symbols/config: `mdio_gpio_info`, GPIO indices `MDC/MDIO/MDO`, line-direction callbacks, and `mdio_gpio_bus_init()`. Supports a separate output pin (`mdo`) and a compatibility quirk for `"microchip,mdio-smi0"` overriding clause 22 opcodes.

Dependencies/integration: Uses gpiod consumer API, `alloc_mdio_bitbang()`, and `of_mdiobus_register()`. Device-tree alias `mdio-gpio` is used to build stable bus IDs.

Risks/study notes: Direction handling changes meaning when `mdo` exists: the shared `mdio` line becomes effectively input-only. The Microchip compatibility mode is easy to miss because it mutates the generic bitbang controller after allocation.
