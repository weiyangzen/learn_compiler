# Research: sources/bpf-next/arch/mips/bcm63xx/nvram.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm63xx/nvram.c`
Purpose: BCM963xx NVRAM parser/cache with MAC address allocation helpers. Important symbols: static `nvram`, `bcm63xx_nvram_init()`, `bcm63xx_nvram_get_name()`, `bcm63xx_nvram_get_mac_address()`, `bcm63xx_nvram_get_psi_size()`. Dependencies: `linux/bcm963xx_nvram.h`, checksum helper, CPU-specific cable-modem fallback. Integration: board detection and device registration consume board name, MAC pool, PSI size. Risks/study notes: checksum failure only warns; MAC allocation mutates a single global counter and assumes a contiguous address pool.
