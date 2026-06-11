# Research: sources/bpf-next/arch/arm/mach-orion5x/terastation_pro2-setup.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-orion5x/terastation_pro2-setup.c`
Purpose: legacy setup for Buffalo Terastation Pro II/Live. Key areas are NOR registration, PCI GPIO IRQ routing, RTC hookup, and UART1 microcontroller shutdown protocol (`tsp2_micon*`, `tsp2_power_off`). Integration role: close cousin of Kurobox-style bring-up, using shared Orion init with a board-specific power controller. Risks/study: same UART-protocol fragility as Kurobox, plus PCI device assumptions hard-coded to one slot IRQ.
