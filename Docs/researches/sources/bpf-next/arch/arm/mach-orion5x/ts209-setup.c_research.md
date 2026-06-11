# Research: sources/bpf-next/arch/arm/mach-orion5x/ts209-setup.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-orion5x/ts209-setup.c`
Purpose: legacy setup for QNAP TS-109/TS-209. Important pieces are NOR partition layout, PCI GPIO IRQ routing, button and RTC registration, SATA/Ethernet/UART init, MAC extraction via shared `tsx09` helper, and power-off via `qnap_tsx09_power_off`. Integration role: standard Orion board file that also depends on external `tsx09-common` code not shown. Risks/study: several behaviors, especially MAC/power-off, are delegated to unavailable shared helpers.
