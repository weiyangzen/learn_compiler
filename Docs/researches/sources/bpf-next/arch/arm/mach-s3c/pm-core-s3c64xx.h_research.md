# Research: sources/bpf-next/arch/arm/mach-s3c/pm-core-s3c64xx.h

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/pm-core-s3c64xx.h`
- Purpose: S3C64XX-specific inline PM hooks used by the common suspend flow; handles EINT pending clear, sleep GPIO mode enable/disable, and wakeup-allow masks.
- Dependencies/integration: relies on GPIO and clock register macros from `regs-gpio.h`, `regs-clock.h`, and `map.h`. Risks: most hooks are empty stubs, so behavior is driven by a few registers only; wake-allow macros are compile-time broad masks, not runtime policy.
