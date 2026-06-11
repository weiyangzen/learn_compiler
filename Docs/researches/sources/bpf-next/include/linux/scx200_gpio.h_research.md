# Research: sources/bpf-next/include/linux/scx200_gpio.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/scx200_gpio.h`
- Purpose: inline GPIO access helpers for SCx200 hardware, built on a shadow register model and port I/O.
- Important symbols/configuration: exports `scx200_gpio_configure()`, globals for base/shadow/ops, presence check, and inline operations `scx200_gpio_get/current/set_high/set_low/set/change`. Macro helpers compute bank, IO address, shadow pointer, and bit index; `__SCx200_GPIO_OUT` issues `outsl`.
- Dependencies/integration/risk/study notes: integrates with low-level x86-style port I/O, bitops, and the platform globals defined elsewhere. Risks are macro side effects, implicit reliance on `inl/outsl/set_bit/clear_bit/change_bit` visibility, no locking in these inlines, and shadow-vs-hardware divergence if multiple writers exist. Study the banking math and shadow semantics first.
