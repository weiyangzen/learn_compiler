# Research: sources/bpf-next/drivers/power/reset/qnap-poweroff.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/qnap-poweroff.c`
Purpose: QNAP/Synology board poweroff via a UART command sent to a microcontroller.

Important symbols/config: match data supplies baud and one-byte command (`'A'` or `'1'`); handler reprograms UART1 divisor/LCR/IER/FCR/MCR and writes the poweroff command to TX. Probe maps the MMIO range, gets the UART clock, and claims global `pm_power_off`.

Dependencies/integration: serial register definitions, platform clock, OF compatible, and legacy `pm_power_off`.

Risks/study notes: hijacks UART1 unconditionally at shutdown; only one poweroff handler may own `pm_power_off`, and this driver explicitly refuses if one is already present.
