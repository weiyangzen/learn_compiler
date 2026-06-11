# Research: sources/bpf-next/arch/mips/bcm47xx/prom.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm47xx/prom.c`
Purpose: BCM47xx PROM setup, memory sizing by alias probing, early 8250 console, and partial highmem probing for BCMA systems. Important symbols: `prom_init_mem()`, `lowmem`, `bcm47xx_prom_highmem_init()`, `bcm47xx_set_system_type()`. Dependencies: BMIPS CBR caching, SSB chipcommon UART location, memblock, optional BCMA highmem/TLB helpers. Integration: very early boot path before full bus init. Risks/study notes: memory detection is heuristic and intentionally reuses CFE memory; highmem path only warns and does not register extra RAM; alias probing and temporary TLB mapping are fragile areas.
