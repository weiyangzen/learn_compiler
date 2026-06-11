# Research: sources/bpf-next/arch/powerpc/platforms/embedded6xx/ls_uart.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/ls_uart.c`
Purpose: AVR microcontroller UART interface for Linkstation watchdog and power commands.

Important symbols/configuration: `avr_uart_configure()`, `avr_uart_send()`, workqueue-based watchdog disarm sequence `wd_stop()`, OF lookup of `/soc10x/serial@80004500`, and `machine_late_initcall(linkstation, ls_uarts_init)`.

Dependencies: 8250 register definitions, OF resource mapping, workqueues, UART clock property, `mpc10x.h` exports.

Integration role: initializes the UART path used later by Linkstation restart/power-off routines and proactively disables the AVR watchdog after boot.

Risks: dereferences `clock-frequency` property without validating returned pointer length. Uses magic ASCII command string and repeated character writes; protocol correctness is hardware-specific. Initialization disables local IRQs briefly around UART reset.

Study notes: the watchdog disarm logic is worth tracing; it explains why `linkstation.c` can later send single-character control commands.
