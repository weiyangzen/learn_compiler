# Research: sources/bpf-next/arch/arm/include/debug/icedcc.S

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/debug/icedcc.S`
Purpose: debug output over ARM EmbeddedICE DCC rather than UART. Key symbols/config: CPU-family-specific `senduart`, `busyuart`, and `waituarttxrdy` implementations using coprocessor 14 accesses. Dependencies/integration: used when semihost/UART is unavailable but debug DCC exists. Risks/study notes: register interface differs across ARMv6+/XScale/older cores; this path is entirely debug-hardware dependent.
