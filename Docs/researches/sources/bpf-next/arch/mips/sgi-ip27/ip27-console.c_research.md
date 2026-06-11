# Research: sources/bpf-next/arch/mips/sgi-ip27/ip27-console.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-console.c`
- Purpose: early console output for IP27 through the IOC3 UART described by KL config.
- Key symbols: `console_uart()`, `prom_putchar()`, `IOC3_CLK`, `IOC3_FLAGS`.
- Dependencies/integration: chooses the console node via `master_nasid` or current NASID and dereferences `KL_CONFIG_CH_CONS_INFO(nasid)->memory_base`.
- Risks/study notes: entirely polling-based. Console access depends on firmware configuration data remaining valid.
