# Research: sources/bpf-next/arch/arm/mach-pxa/pxa2xx-regs.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/pxa2xx-regs.h`
Purpose: register and bitfield definitions for PXA2xx power manager, reset controller, clock block, and related low-level state. Key symbols/config: `PMCR/PSSR/PSPR/PWER/...`, wakeup bits, `PCFR_*`, `RCSR_*`, `CCCR/CCSR/CKEN/OSCC`, and `PWRMODE_*`. Dependencies/integration: used heavily by PM, reset, pinmux, and board power-control code. Risks/study notes: this file mixes MMIO register macros with semantic bit definitions; some comments note incomplete understanding (`PCMD_SQC` FIXME).
