# Research: sources/bpf-next/drivers/usb/serial/io_ti.h

Source group: `group-003453-49278706e13f`
Grouped report: `Docs/researches/groups/group-003453-49278706e13f_research.md`

## `sources/bpf-next/drivers/usb/serial/io_ti.h`
- Purpose: TI UMP protocol header for the Edgeport driver. It defines UART register locations, line settings, vendor command IDs, DMA descriptor layout, and interrupt-code decoding.
- Important symbols/configuration:
  - Address spaces: `DTK_ADDR_SPACE_XDATA`, `DTK_ADDR_SPACE_I2C_TYPE_II/III`.
  - UART MMIO layout: `UMPMEM_BASE_UART1/2`, `UMPMEM_OFFS_UART_LSR`.
  - UART config enums: `UMP_UART_CHAR*`, parity constants, stop-bit constants.
  - LSR masks: `UMP_UART_LSR_*`; note `UMP_UART_LSR_DATA_MASK` maps to generic `LSR_*` bits from serial definitions.
  - Port control commands: `UMPC_SET_CONFIG`, `UMPC_OPEN_PORT`, `UMPC_CLOSE_PORT`, `UMPC_MEMORY_READ/WRITE`, modem-line toggles, reset/copy-download commands.
  - Data structures: `out_endpoint_desc_block`, `ump_uart_config`, `ump_interrupt`.
  - Interrupt decoding macros: `TIUMP_GET_PORT_FROM_CODE`, `TIUMP_GET_FUNC_FROM_CODE`.
- Dependencies:
  - Consumed directly by `io_ti.c`.
  - Relies on generic UART status macros (`LSR_*`) being available through other includes in the C file.
- Integration role:
  - Encodes the ABI between host driver and TI firmware for both control-plane configuration and limited memory inspection.
  - Supplies packed structures and bit layouts required for correctly formatted control transfers.
- Risks:
  - Mixed naming/bit conventions require careful endian handling; `io_ti.c` explicitly swaps some indices before control transfers.
  - `TIUMP_GET_PORT_FROM_CODE` only extracts one bit of port number, matching the driver’s 2-port-function model.
  - `UMP_UART_LSR_DATA_MASK` depends on host-side `LSR_*` values rather than device-native ones, which is subtle.
- Study notes:
  - Best read alongside `change_port_settings()` and interrupt handling in `io_ti.c`.
  - This file is protocol-heavy; most complexity is not algorithms but exact values and packed-field meanings.
