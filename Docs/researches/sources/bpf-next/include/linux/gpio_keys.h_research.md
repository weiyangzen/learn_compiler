# Research: sources/bpf-next/include/linux/gpio_keys.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/gpio_keys.h`
- Purpose: platform-data definitions for the `gpio_keys` input driver.
- Important symbols/config: `struct gpio_keys_button` describes key code, GPIO or IRQ wiring, polarity, debounce, wake behavior, disable-ability, axis value, and optional dedicated wake IRQ; `struct gpio_keys_platform_data` groups buttons plus poll interval, autorepeat, enable/disable hooks, and input device name.
- Dependencies/integration: integrates GPIO/IRQ-backed buttons with the input subsystem.
- Risks: header still exposes legacy integer `gpio` and `irq` fields; semantics depend on driver mode (interrupt-driven vs polling).
- Study notes: good example of older Linux board-data style device description.
