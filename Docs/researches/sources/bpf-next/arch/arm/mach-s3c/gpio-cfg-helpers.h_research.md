# Research: sources/bpf-next/arch/arm/mach-s3c/gpio-cfg-helpers.h

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/gpio-cfg-helpers.h`
Provides inline wrappers that dispatch GPIO config/pull operations through `struct samsung_gpio_chip`’s function pointers. It is intentionally tiny but central to keeping generic GPIO API code independent of bank-specific register layouts.
