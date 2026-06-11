# Research: sources/bpf-next/drivers/gpio/gpio-mvebu.c

Source group: `group-001311-42bd275c6693`
Grouped report: `Docs/researches/groups/group-001311-42bd275c6693_research.md`

## `sources/bpf-next/drivers/gpio/gpio-mvebu.c`
- Purpose: Full-featured Marvell EBU GPIO driver supporting several SoC register layouts, GPIO IRQs, and optional simple PWM/blink functionality on GPIO lines.
- Important symbols/configuration: variant-specific register accessors for Orion/MV78200/Armada XP/A8K; `mvebu_gpio_irq_set_type()` uses input polarity and both-edge emulation; `struct mvebu_pwm` reuses blink counters as PWM outputs.
- Dependencies/integration: OF platform driver; regmap-backed MMIO or syscon-backed register access depending on variant; optional IRQ domain with generic chips; optional PWM chip registration.
- Risks/study notes: both-edge IRQ mode is explicitly race-prone because it flips input polarity after each interrupt; probe ignores the return value of `devm_gpiochip_add_data()` in visible code; suspend/resume preserves both GPIO and PWM state across several SoC-specific mask register layouts.
