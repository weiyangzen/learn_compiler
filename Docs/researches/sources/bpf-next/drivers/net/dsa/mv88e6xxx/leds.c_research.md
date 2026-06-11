# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/leds.c

Source group: `group-002371-8917afd17c1a`
Grouped report: `Docs/researches/groups/group-002371-8917afd17c1a_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/leds.c`
- Purpose: exposes per-port LEDs through the Linux LED class, supporting forced on/off, hardware blinking, and limited `netdev` hardware triggers.
- Important symbols: `mv88e6xxx_port_led_read/write()` drive the indirect port LED control register; `mv88e6352_led_hwconfigs[]` is the main policy table mapping ports/LED index/rules/fiber/blink to selector values; `mv88e6xxx_port_setup_leds()` binds firmware child nodes to `led_classdev`s.
- Integration: depends on port register access, per-port firmware nodes, DSA user ports for trigger device association, and the LED core’s hw-control API.
- Risks and study notes: selector support is explicitly table-driven for 6352-style hardware only; unsupported blink periods fall back with `-EINVAL`, and trigger decoding ignores special properties like fiber/blink when mapping selector back to rules.
