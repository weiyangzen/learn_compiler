# Research: sources/bpf-next/arch/arm/mach-s3c/gpio-cfg.h

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/gpio-cfg.h`
Defines Samsung GPIO configuration abstractions: pull enums, `struct samsung_gpio_cfg`, special-function encoding macros, and exported config/pull helper APIs. This is the public contract for legacy Samsung GPIO muxing; incorrect `S3C_GPIO_SPECIAL()` handling would misprogram register bitfields.
