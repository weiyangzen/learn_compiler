# Research: sources/bpf-next/arch/arm/include/debug/zynq.S

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/debug/zynq.S`
Purpose: Zynq PS UART early debug backend. Important symbols/config: status/FIFO offsets, `UART0/1_PHYS/VIRT`, `IS_ENABLED(CONFIG_DEBUG_ZYNQ_UART1)` selection, and TX-empty/full polling. Dependencies/integration: standard include for `debug.S`, with endian correction on status reads. Risks/study: `waituarttxrdy` waits for `TXEMPTY`, while `busyuart` waits for FIFO not-full; naming differs from some backends, so compare call sites carefully.
