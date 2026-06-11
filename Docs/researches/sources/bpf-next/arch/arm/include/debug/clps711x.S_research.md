# Research: sources/bpf-next/arch/arm/include/debug/clps711x.S

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/debug/clps711x.S`
Purpose: early debug UART macros for CLPS711X. Key symbols/config: UART1/2 phys/virt selection, `SYSFLG_UBUSY`, `UARTDR`, and polling in `busyuart`. Dependencies/integration: early serial debug on CLPS711X platforms. Risks/study notes: transmit-ready/CTS are no-ops; only busy polling is implemented.
