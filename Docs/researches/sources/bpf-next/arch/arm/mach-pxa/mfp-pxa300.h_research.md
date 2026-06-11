# Research: sources/bpf-next/arch/arm/mach-pxa/mfp-pxa300.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/mfp-pxa300.h`
Purpose: PXA300/PXA310-specific MFP macro catalog. Key symbols/config: variant GPIO defaults, chip-select, AC97, I2C, QCI, keypad, LCD/mini-LCD, MMC1/2/3, SSP1-4, UART1-3, USB host/P2/P3/UTMI/ULPI, PWM, CIR, and miscellaneous signal mappings. Dependencies/integration: used by PXA300/PXA310 board/SoC code together with the generic `mfp-pxa3xx` runtime. Risks/study notes: many macros are `#ifdef CONFIG_CPU_PXA300` or `CONFIG_CPU_PXA310`, so availability depends on exact CPU selection rather than broad PXA3xx support.
