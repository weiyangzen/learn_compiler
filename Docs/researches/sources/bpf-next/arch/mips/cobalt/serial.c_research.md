# Research: sources/bpf-next/arch/mips/cobalt/serial.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cobalt/serial.c`
- Purpose: registers the Cobalt UART as a `serial8250` platform device with one memory-mapped port.
- Important symbols: `cobalt_serial8250_port`, MMIO resource `0x1c800000-0x1c800007`, IRQ `SERIAL_IRQ`, init `cobalt_uart_add`.
- Dependencies/config: board IDs from `cobalt.h`, `serial8250` platform data, `irq.h`.
- Integration role: early/normal serial support for boards that actually have a UART.
- Risks: Qube1 skips registration entirely; all port parameters are fixed.
- Study notes: the port uses `UPIO_MEM`, `UPF_IOREMAP`, `UPF_BOOT_AUTOCONF`, and `UPF_SKIP_TEST`, which is typical for board-wired 8250 blocks.
