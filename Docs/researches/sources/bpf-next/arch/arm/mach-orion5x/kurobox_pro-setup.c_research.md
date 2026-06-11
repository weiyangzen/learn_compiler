# Research: sources/bpf-next/arch/arm/mach-orion5x/kurobox_pro-setup.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-orion5x/kurobox_pro-setup.c`
Purpose: legacy setup for Buffalo Kurobox Pro/Linkstation Pro/Live. Important areas are NOR/NAND resources, PCI disable/init, SATA/I2C/UART/XOR bring-up, and a UART1 microcontroller protocol used for power-off (`kurobox_pro_micon*`, `kurobox_pro_power_off`). Integration role: shared init body for two machine descriptors, with board-specific storage mapping and shutdown behavior layered on Orion common code. Risks/study: UART microcontroller protocol is timing/ACK sensitive and board-firmware dependent.
