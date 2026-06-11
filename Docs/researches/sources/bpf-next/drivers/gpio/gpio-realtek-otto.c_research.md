# Research: sources/bpf-next/drivers/gpio/gpio-realtek-otto.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-realtek-otto.c`
- Purpose: Realtek Otto-family GPIO driver with configurable port ordering, endianness, edge IRQs, and optional per-CPU interrupt routing masks.
- Important symbols/config: `realtek_gpio_ctrl`, quirk flags `GPIO_INTERRUPTS_DISABLED`, `GPIO_PORTS_REVERSED`, `GPIO_INTERRUPTS_PER_CPU`, `intr_mask[]`/`intr_type[]` shadow arrays, IMR packing helpers `line_imr_pos*()`.
- Dependencies/integration: `gpio_generic_chip_init()`, OF match data selects quirks, optional second MMIO resource for CPU IRQ masks, chained parent IRQ via `parent_handler`.
- Risks: only edge IRQ types are accepted; IMR combines mask and type so software shadow state must remain coherent; the “interrupts disabled” quirk explicitly avoids risky ISR/IMR port-order mismatches.
- Study notes: non-reversed devices use big-endian packed accessors; `init_hw` clears ISR, rewrites every line IMR, and enables all per-CPU masks present in `cpu_irq_maskable`.
