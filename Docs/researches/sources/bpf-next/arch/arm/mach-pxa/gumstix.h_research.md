# Research: sources/bpf-next/arch/arm/mach-pxa/gumstix.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/gumstix.h`
Purpose: board-local GPIO/IRQ definitions for Gumstix peripherals and expansion hooks. Key symbols/config: reset, USB detect/pullup, SD/MMC detect, Ethernet reset/IRQ lines, CF slot GPIOs/IRQs, and externs for `am200_init()`/`am300_init()`. Dependencies/integration: consumed by `gumstix.c` and expansion drivers to share pin numbers and IRQ translations. Risks/study notes: many macros encode both GPIO numbers and mode assumptions; this header is effectively the board wiring contract.
