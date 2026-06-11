# Research: sources/bpf-next/arch/mips/sgi-ip30/ip30-console.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip30/ip30-console.c`
- Purpose: early console output on IP30 via a fixed IOC3 UART mapping.
- Key symbols: `console_uart()`, `prom_putchar()`.
- Dependencies/integration: hardcodes IOC3 base `0x900000001f600000` and uses polled MMIO with `cpu_relax()`.
- Risks/study notes: unlike IP27, this path does not consult firmware/KL config; the console address is a fixed ABI assumption.
