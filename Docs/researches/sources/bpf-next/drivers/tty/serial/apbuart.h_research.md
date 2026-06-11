# Research: sources/bpf-next/drivers/tty/serial/apbuart.h

Source group: `group-003380-97bfef119cab`
Grouped report: `Docs/researches/groups/group-003380-97bfef119cab_research.md`

## `sources/bpf-next/drivers/tty/serial/apbuart.h`
- Purpose: hardware definition header for GRLIB APBUART; supplies register layout, status/control bit masks, and raw MMIO access macros consumed by `apbuart.c`.
- Important symbols/config: `struct grlib_apbuart_regs_map`, `struct amba_prom_registers`, `UART_STATUS_*`, `UART_CTRL_*`, and helper macros like `UART_GET_CHAR()`, `UART_PUT_CTRL()`, `UART_RX_DATA()`, `UART_TX_READY()`.
- Dependencies: only `asm/io.h`; all accessors use `__raw_readl/__raw_writel`, so ordering/endian assumptions are pushed to the platform.
- Integration role: effectively the ABI contract between the driver and the APBUART block; also exposes `UART_NR` and a file-scope `grlib_apbuart_port_nr` used by the C file.
- Risks/study notes: raw accessors omit stronger barriers; `grlib_apbuart_port_nr` is defined in the header rather than declared `extern`, which is safe here only because the header appears intended for a single C user.
