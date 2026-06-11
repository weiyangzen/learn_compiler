# Research: sources/bpf-next/arch/arm/mach-pxa/mfp-pxa320.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/mfp-pxa320.h`
Purpose: PXA320-specific MFP macro catalog. Key symbols/config: GPIO defaults, chip-select, AC97, I2C, QCI, keypad, LCD/mini-LCD, MMC1/2, one-wire, SSP1-4, UART1-3, USB 2.0 UTMI, USB host/P2/P3, PWM, and various misc signal mappings. Dependencies/integration: consumed by PXA320 code through the common PXA3xx MFP framework. Risks/study notes: many signals share pins with radically different peripheral roles; this header is large enough that board-specific pin audits matter.
