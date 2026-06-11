# Research: sources/bpf-next/drivers/gpio/gpio-rcar.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-rcar.c`
- Purpose: Renesas R-Car bank GPIO driver with per-bank MMIO, GPIO direction/value control, IRQ support, runtime PM, and suspend/resume state restore.
- Important symbols/config: `gpio_rcar_priv`, `gpio_rcar_info` feature flags (`has_outdtsel`, `has_both_edge_trigger`, `has_always_in`, `has_inen`), DT match table selecting Gen1..Gen4 behavior, `gpio_rcar_config_interrupt_input_mode()`, `gpio_rcar_enable_inputs()`.
- Dependencies/integration: platform driver, OF match data, pinctrl GPIO request/free, `gpiochip_add_data()`, shared parent IRQ via `devm_request_irq()`, PM hooks via `DEFINE_SIMPLE_DEV_PM_OPS`.
- Risks: behavior varies materially by SoC generation; `get()`/`get_multiple()` have Gen3 “always readable input” special-casing; wake-path accounting is manual; resume reconstructs bank state by replaying GPIO/IRQ configuration rather than raw register restore.
- Study notes: `gpio-ranges` third cell determines `ngpio`; Gen4 explicitly enables valid inputs through `INEN`; IRQ masking uses `INTMSK/MSKCLR`, while suspend stores `IOINTSEL/INOUTSEL/OUTDT/INTMSK/POSNEG/EDGLEVEL/BOTHEDGE`.
