# Research: sources/bpf-next/drivers/net/mdio/mdio-mux-mmioreg.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-mux-mmioreg.c`
Purpose: Generic MDIO mux driver for a memory-mapped selector register of width 8/16/32 bits.

Important symbols/config: `mdio_mux_mmioreg_switch_fn()` ioremaps the selector register on each switch, applies `mux-mask`, and writes the desired child value if changed. Probe validates resource size and child `reg` values against the mask.

Dependencies/integration: Pure generic mux glue over OF resources and `mdio_mux_init()`.

Risks: Repeated `ioremap/iounmap` on each switch is simple but potentially slow. Selector semantics depend entirely on DT `mux-mask` and child `reg` properties, so configuration correctness matters more than driver logic.
