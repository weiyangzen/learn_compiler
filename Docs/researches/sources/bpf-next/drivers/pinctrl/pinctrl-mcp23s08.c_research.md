# Research: sources/bpf-next/drivers/pinctrl/pinctrl-mcp23s08.c

Source group: `group-003020-1b65ca7d3580`
Grouped report: `Docs/researches/groups/group-003020-1b65ca7d3580_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-mcp23s08.c`
- Purpose: common core for MCP23x08/MCP23x17/MCP23x18 GPIO expanders over I2C/SPI. It provides regmap accessors, gpiochip ops, pull-up pinconf, and nested IRQ handling.
- Important symbols/config: register map definitions (`MCP_*`, `IOCON_*`), exported `mcp23x08_regmap` / `mcp23x17_regmap`, gpio ops (`mcp23s08_direction_*`, `mcp23s08_get/set*`), IRQ core (`mcp23s08_irq*`), and shared probe entry `mcp23s08_probe_one()`.
- Dependencies/integration: frontends fill `struct mcp23s08`, `regmap`, IRQ, and `pinctrl_desc.name`, then call `mcp23s08_probe_one()`. Pinctrl support is pinconf-only; `pinctrl_ops` intentionally report no groups.
- Risks/study notes: IRQ handling is subtle because reading `GPIO` clears interrupts and `INTF`/`INTCAP` semantics differ across banks; the code comments explain why it checks more than `INTF`. `reset_gpio` is acquired but not used in visible code.
