# Research: sources/bpf-next/drivers/gpio/gpio-aspeed-sgpio.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-aspeed-sgpio.c`
- Purpose: Aspeed serial GPIO controller driver for AST24xx/25xx/26xx/27xx SGPIO hardware, modeling paired input/output serial lines and optional per-input IRQs.
- Important symbols/config: abstraction is split between per-generation low-level ops (`aspeed_sgpio_llops`) and pdata (`pin_mask`, config register offset); logical GPIO space doubles the configured external pin count because even offsets are inputs and odd offsets are outputs; IRQ valid-mask initialization strips out output-only odd lines.
- Dependencies/integration/risk/study notes: depends on clock rate, `ngpios`, and `bus-frequency` properties to program the SGPIO divider and enable register; generation 4 and 7 hardware have different register shapes; good study targets are the even/odd line model, generation-specific register access helpers, and reset-tolerance support via `PIN_CONFIG_PERSIST_STATE`.
