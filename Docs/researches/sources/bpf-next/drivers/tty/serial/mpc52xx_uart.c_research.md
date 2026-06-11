# Research: sources/bpf-next/drivers/tty/serial/mpc52xx_uart.c

Source group: `group-003384-ab721d841f6d`
Grouped report: `Docs/researches/groups/group-003384-ab721d841f6d_research.md`

## `sources/bpf-next/drivers/tty/serial/mpc52xx_uart.c`
Purpose: Linux `uart_port` driver for Freescale MPC52xx/MPC512x PSC blocks used in UART mode, including console support and OF-based enumeration/probing.

Important symbols/configuration:
- `struct psc_ops` is the central hardware-abstraction layer; chip families plug different FIFO, IRQ, clock, and baudrate logic through `mpc52xx_psc_ops`, `mpc5200b_psc_ops`, `mpc512x_psc_ops`, and `mpc5125_psc_ops`.
- Global `psc_ops` is selected from OF match data during enumeration and then used everywhere in runtime paths.
- `mpc52xx_uart_ports[]` stores all serial-core ports; `mpc52xx_uart_nodes[]` maps DT nodes to tty indices.
- `mpc52xx_uart_ops` wires serial core callbacks; `mpc5xxx_uart_process_int()` is the shared interrupt work loop.
- `CONFIG_PPC_MPC52xx` and `CONFIG_PPC_MPC512x` gate materially different implementations: classic PSC status/IMR handling vs FIFO-controller-driven MPC512x paths.
- `CONFIG_SERIAL_MPC52xx_CONSOLE` adds console init/setup/write and early OF enumeration.

Dependencies:
- Serial core (`uart_*`, `uart_port_tx`, `uart_add_one_port`, console helpers).
- OF/platform APIs, clock framework, PPC-specific PSC register definitions from `<asm/mpc52xx*.h>`.
- MPC512x depends on separate FIFO controller mapping, shared IRQ, and extra clocks (`mclk`, `ipg`).

Integration role:
- Binds DT compatibles such as `fsl,mpc5200-psc-uart`, `fsl,mpc5121-psc-uart`, `fsl,mpc5125-psc-uart`.
- Registers a `uart_driver` exposing `ttyPSC*`, and optionally a console.
- On MPC512x, driver init also initializes the global PSC FIFO controller before platform probing.

Risks:
- `psc_ops` is global rather than per-port, so mixed compatible variants in one system would be fragile; the code implicitly assumes one effective hardware family/model behavior at a time.
- Comments acknowledge possible races if PSC status bits lag FIFO accesses; RX/TX ready logic depends heavily on those bits.
- `read_status_mask` is reused as a shadow interrupt-mask field on some paths and as temporary interrupt-save storage on others; that is subtle and easy to break.
- FIFO/clock init and shared IRQ handling on MPC512x are global-state heavy (`psc_fifoc`, `psc_fifoc_irq`, clock arrays).

Study notes:
- Read `psc_ops` first, then compare `mpc52xx_psc_*`, `mpc512x_psc_*`, and `mpc5125_psc_*` to understand which register semantics differ.
- The main receive/transmit behavior is concentrated in `mpc52xx_uart_int_rx_chars()`, `mpc52xx_uart_int_tx_chars()`, and `mpc5xxx_uart_process_int()`.
- Device-tree enumeration (`mpc52xx_uart_of_enumerate`) happens before probe and even before console registration, so tty numbering is DT-order driven.
