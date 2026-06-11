# Research: sources/bpf-next/sound/aoa/core/gpio-feature.c

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/sound/aoa/core/gpio-feature.c`
Implements GPIO control via direct PowerMac feature calls. Important symbols are the GPIO lookup helpers, `FTR_GPIO`-generated set/get methods, interrupt-backed notify support, detection readers, and exported `ftr_gpio_methods`. Dependencies are Open Firmware nodes/properties, PMAC feature APIs, IRQ mapping/requesting, and delayed work; integration role is one backend for `struct gpio_methods`. Risks/study notes: file-level globals hold machine GPIO numbers/state, active polarity varies per property, and detection notifications rely on dual-edge IRQ setup plus delayed work to run callbacks safely.
