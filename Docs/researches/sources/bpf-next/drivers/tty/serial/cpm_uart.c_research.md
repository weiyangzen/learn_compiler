# Research: sources/bpf-next/drivers/tty/serial/cpm_uart.c

Source group: `group-003381-af43651432d7`
Grouped report: `Docs/researches/groups/group-003381-af43651432d7_research.md`

## `sources/bpf-next/drivers/tty/serial/cpm_uart.c`
- Core serial driver for Freescale CPM SMC/SCC UARTs, covering buffer-descriptor DMA-style IO, OF probing, console, poll mode, GPIO modem lines, and CPM1/CPM2 differences.
- Key symbols: `struct uart_cpm_port` usage throughout, BD-driven RX/TX paths (`cpm_uart_int_rx`, `cpm_uart_tx_pump`, `cpm_uart_initbd`), hardware init split by block type (`cpm_uart_init_scc`, `cpm_uart_init_smc`), and console/poll helpers built on `cpm_uart_early_write`.
- Dependencies/integration: CPM DPRAM/MURAM allocation, CPM command interface (`cpm_command`, `cpm_setbrg`), device-tree properties (`fsl,cpm-brg`, `fsl,cpm-command`), Linux serial core, OF IRQ/address helpers, DMA-coherent host buffers, and optional GPIO descriptors for modem signals.
- Risks/study notes: heavy reliance on architecture-specific CPM headers and big-endian MMIO semantics; console and non-console paths allocate buffers differently; `probe_index++` determines line numbering rather than DT aliases; multiple paths busy-wait or sleep around TX drain and BD state, so shutdown/console timing is a key area to trace.
