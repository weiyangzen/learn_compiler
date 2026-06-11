# Research: sources/bpf-next/arch/arm/mach-s3c/gpio-core.h

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/gpio-core.h`
Declares the internal `samsung_gpio_chip` wrapper, PM hooks, tracking helpers, and bank locking macros used by the Samsung gpiolib implementation. Study note: the wrapper decouples Linux `gpio_chip` from Samsung-specific config/power/IRQ metadata.
