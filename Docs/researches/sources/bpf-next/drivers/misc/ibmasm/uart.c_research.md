# Research: sources/bpf-next/drivers/misc/ibmasm/uart.c

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/ibmasm/uart.c`
- Purpose: optional registration of an 8250-compatible UART exposed by the IBM ASM hardware.
- Important symbols/configuration: `ibmasm_register_uart()` probes ownership by reading `UART_SCR`, configures a `uart_8250_port` on `SCOUT_COM_B_BASE`, registers it, and enables UART interrupts; `ibmasm_unregister_uart()` disables interrupts and unregisters the port.
- Dependencies/integration: compiled only when `CONFIG_SERIAL_8250` is enabled, matching the Makefile and macros in `ibmasm.h`.
- Risks/study notes: UART ownership detection is hardware-specific and binary: scratch-register zero means the service processor owns it, so the OS leaves it alone.
