# Research: sources/bpf-next/drivers/tty/serial/qcom_geni_serial.c

Source group: `group-003386-01eff32783bd`
Grouped report: `Docs/researches/groups/group-003386-01eff32783bd_research.md`

## `sources/bpf-next/drivers/tty/serial/qcom_geni_serial.c`
Purpose: Qualcomm GENI/QUP UART driver supporting two operating styles: console/earlycon in FIFO mode and regular HS UART in DMA mode. It bridges Linux `uart_port`/`uart_driver` APIs to GENI sequencer registers, Qualcomm interconnect voting, OPP/performance domains, runtime PM, wake IRQs, RS485, and early console paths.

Important symbols/configuration:
- Core state is `struct qcom_geni_serial_port`, embedding `struct uart_port`, `struct geni_se`, FIFO/DMA bookkeeping, swap flags, RS485/manual flow, and PM-domain data.
- `struct qcom_geni_device_data` selects console vs UART mode, resource init strategy, rate-setting strategy, and power hook. Match table chooses between classic rate-based devices and SA8255P perf-domain devices.
- TX/RX split by ops table:
  - console ops use FIFO (`qcom_geni_console_pops`)
  - non-console ops use DMA (`qcom_geni_uart_pops`)
- Key setup/control functions: `qcom_geni_serial_port_setup`, `geni_serial_set_rate`, `geni_serial_set_level`, `qcom_geni_serial_set_termios`, `qcom_geni_serial_isr`.
- Early boot support: `qcom_geni_serial_earlycon_setup`, `OF_EARLYCON_DECLARE(...)`.

Dependencies/integration:
- Heavy dependency on Qualcomm GENI helpers from `<linux/soc/qcom/geni-se.h>`: firmware loading, FIFO sizing, DMA prep/unprep, command cancel/abort, ICC bandwidth, mode selection.
- Uses serial core APIs (`uart_add_one_port`, console helpers, RS485 helpers), PM runtime/OPP/domain APIs, DT aliases/properties (`serial`, `hsuart`, `rx-tx-swap`, `cts-rts-swap`), and dedicated wake IRQ handling.
- Probe wires the port into one of two global `uart_driver`s: `ttyMSM` console and `ttyHS` HS UART.

Risks:
- Command-cancel/abort paths are complex and duplicated across FIFO/DMA; partial failure can leave sequencers active or drop data.
- FIFO console path intentionally drops output if watermark never arrives.
- RX DMA restart is eager; repeated prep failures fall back to stop rather than degraded mode.
- `qcom_geni_serial_set_termios` mutates parity bits by ORing flag values into current register contents; correctness depends on prior register state already being sanitized.

Study notes:
- Read in three slices: port discovery/probe, FIFO console path, DMA runtime path.
- The device-data abstraction is the main board/SoC variation point; mode selection is not dynamic.
- Polling helpers exist specifically because early console cannot rely on normal timer/poll infrastructure.
