# Research: sources/bpf-next/arch/arm/mach-orion5x/ts409-setup.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-orion5x/ts409-setup.c`
Purpose: legacy setup for QNAP TS-409 with NOR flash, GPIO LED/button registration, RTC hookup, Ethernet/UART init, and shared `tsx09` MAC/power-off helpers. Integration role: similar to TS209 but no legacy PCI use and with multiple HDD status LEDs. Risks/study: again depends on unseen `tsx09-common`; GPIO-led polarity is board-specific and easy to regress.
