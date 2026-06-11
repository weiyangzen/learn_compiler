# Research: sources/bpf-next/arch/arm/mach-orion5x/net2big-setup.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-orion5x/net2big-setup.c`
Purpose: legacy setup for LaCie 2Big Network, including NOR flash, Ethernet/I2C/SATA, LED behavior, rocker/button input, and SATA power sequencing through CPLD-facing GPIOs. Important symbols are `net2big_sata_power_init()`, `net2big_gpio_leds_init()`, `net2big_power_off()`, and the MPP/lookup/button tables. Integration role: board file with more custom hardware control than average, especially around disk power and LED blink coordination. Risks/study: GPIOs above normal MPP range are manually marked valid, and storage power-up timing is hardware-specific.
