# Research: sources/bpf-next/drivers/input/keyboard/gpio_keys.c

Source group: `group-002018-5b1b54dc4d60`
Grouped report: `Docs/researches/groups/group-002018-5b1b54dc4d60_research.md`

## `sources/bpf-next/drivers/input/keyboard/gpio_keys.c`
- Purpose: general GPIO/IRQ keyboard-switch driver with debounce, wakeup, optional IRQ-only buttons, sysfs enable/disable controls, and support for key/switch/abs events.
- Important symbols/config: per-button state in `struct gpio_button_data`; driver container `struct gpio_keys_drvdata`; DT translation via `gpio_keys_get_devtree_pdata()`; sysfs attrs `keys`, `switches`, `disabled_keys`, `disabled_switches`; wake handling through `wakeirq` and `wakeup_event_action`.
- Dependencies/integration: combines gpiolib descriptors, IRQ core, hrtimers, delayed work, input core, platform data or firmware nodes, and PM wakeup APIs.
- Risks: behavior splits into two substantially different paths: GPIO-backed buttons vs IRQ-only buttons; disable/enable is only allowed for non-shared IRQ buttons marked `can_disable`; wakeup can temporarily swap to a dedicated wake IRQ and reprogram edge type, so board descriptions must be accurate.
- Study notes: debounce can be hardware-backed, hrtimer-backed, or delayed-work-backed depending on GPIO capabilities; GPIO-backed buttons report actual sampled state, while IRQ-only buttons synthesize a release after `release_delay`.
