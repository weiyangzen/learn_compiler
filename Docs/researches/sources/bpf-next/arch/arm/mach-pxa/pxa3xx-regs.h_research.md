# Research: sources/bpf-next/arch/arm/mach-pxa/pxa3xx-regs.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/pxa3xx-regs.h`
Purpose: register and bit definitions specific to PXA3xx power/clock domains. Key symbols/config: MPMU registers (`PMCR`, `PWER`, `PCMD`), slave PMU (`ASCR`, `ARSR`, `AD*ER/SR`, `AD*R`), wake-source bitmasks `ADXER_*`, power-mode values, and application clock registers `ACCR/CKENA/B/C`. Dependencies/integration: used by PXA3xx PM, reset, and MFP resume code. Risks/study notes: many wakeup bits correspond to muxed peripherals rather than raw IRQs, which explains the translation logic in `pxa3xx.c`.
