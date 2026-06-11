# Research: sources/bpf-next/sound/aoa/aoa-gpio.h

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/sound/aoa/aoa-gpio.h`
Defines the GPIO abstraction used by AOA fabrics/codecs. Important symbols are `struct gpio_methods`, `struct gpio_notification`, `struct gpio_runtime`, and `enum notify_type`; they abstract amp muting, reset, detection, and asynchronous notifications. Integration role is the contract implemented by `gpio-feature.c` and `gpio-pmf.c`; study note: notifications are explicitly process-context via delayed work.
