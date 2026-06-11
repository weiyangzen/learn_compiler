# Research: sources/bpf-next/include/linux/leds.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/leds.h`
This is the main LED subsystem header: core enums and naming data, the full `struct led_classdev`, class registration APIs, brightness/blink/pattern/sysfs helpers, trigger APIs (`struct led_trigger` and trigger registration/event functions), and generic platform data for GPIO LEDs and lookup tables. It depends on device model, locking primitives, timers/workqueues, DT LED bindings, and optional trigger/hw-changed configs.

Integration role is foundational across virtually all LED drivers and triggers. Risks/study points are the split between atomic `brightness_set` and sleepable `brightness_set_blocking`, the layered software/hardware blink behavior, feature flags packed into `flags/work_flags`, and large `#ifdef CONFIG_LEDS_TRIGGERS` behavior changes that replace trigger support with stubbed no-ops.
