# Research: sources/bpf-next/arch/arm/mach-orion5x/common.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-orion5x/common.c`
Purpose: shared Orion5x platform bring-up: IO mapping, fixed TCLK registration, EHCI/Ethernet/I2C/SATA/SPI/UART/XOR/CESA/watchdog helpers, MBUS init, timer init, SoC identification, restart, and ATAG memory fixup. Important symbols include `orion5x_map_io()`, `orion5x_init_early()`, `orion5x_setup_wins()`, `orion5x_init()`, `orion5x_restart()`, and `tag_fixup_mem32()`. Integration role: this is the subtree’s central hardware abstraction layer used by nearly every legacy board file and the DT machine. Risks/study: initialization order is delicate, especially MBUS windows before peripheral registration and variant-dependent crypto/watchdog behavior.
