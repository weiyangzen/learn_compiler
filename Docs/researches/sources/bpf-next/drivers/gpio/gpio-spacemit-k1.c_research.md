# Research: sources/bpf-next/drivers/gpio/gpio-spacemit-k1.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-spacemit-k1.c`
- Purpose: SpacemiT K1/K3 GPIO driver registering four 32-line banks from one register block, with bank-local nested IRQ domains and SoC-specific register layouts.
- Important symbols/config: `spacemit_gpio_data` tables for K1/K3 offsets and bank strides, `spacemit_gpio_bank`, `irq_mask/irq_rising_edge/irq_falling_edge`, `spacemit_gpio_add_bank()`.
- Dependencies/integration: MMIO resource, shared parent IRQ, required `"core"` and `"bus"` clocks, `gpio_generic_chip_init()` per bank, OF instance matching via `of_node_instance_match`.
- Risks: IRQ type handling only tracks rising/falling edge masks; there is no explicit locking around software IRQ shadow state or register writes; all banks share one threaded parent IRQ.
- Study notes: each bank is a separate gpiochip with `ngpio = 32`; after registration the IRQ domain bus token is forced to `DOMAIN_BUS_WIRED` to select three-cell OF semantics.
