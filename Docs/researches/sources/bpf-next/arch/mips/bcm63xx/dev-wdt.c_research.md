# Research: sources/bpf-next/arch/mips/bcm63xx/dev-wdt.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm63xx/dev-wdt.c`
Purpose: register watchdog platform device. Important symbols: static `bcm7038_wdt_platform_data` using clock `"periph"`, `bcm63xx_wdt_register()` as `arch_initcall`. Dependencies: regset address helper, platform driver expectation of BCM7038-style data. Integration: always present at initcall time. Study note: watchdog resource sizing is uniform through `RSET_WDT_SIZE`.
