# Research: sources/bpf-next/drivers/leds/leds-ip30.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-ip30.c`
Purpose: SGI Octane LED driver exposing two MMIO-backed LEDs (`white:power`, `red:fault`). Key logic is `ip30led_create()`, which maps each platform resource, seeds current brightness from `readl()`, and registers a single-bit LED controlled by `writel(value, reg)`. Dependencies are platform MMIO resources and the LED class. Integration role: fixed two-resource platform driver; risks are direct write of arbitrary brightness values to a 1-bit register and no abstraction beyond resource index conventions.
