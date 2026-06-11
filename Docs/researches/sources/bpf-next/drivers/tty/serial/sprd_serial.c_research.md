# Research: sources/bpf-next/drivers/tty/serial/sprd_serial.c

Source group: `group-003388-0c8666129489`
Grouped report: `Docs/researches/groups/group-003388-0c8666129489_research.md`

## `sources/bpf-next/drivers/tty/serial/sprd_serial.c`
Purpose: Spreadtrum/Unisoc UART driver with optional DMA for TX and RX, platform/DT probing, console and earlycon support, and two timeout-register variants selected by OF match data.

Important symbols/configuration:
- Hardware layout is described through `SPRD_*` register offsets and bitfields for status, interrupts, flow control, FIFO thresholds, and baud divider.
- Match data `sc9836_data` vs `sc9632_data` changes which timeout interrupt bits/register bits are used.
- `struct sprd_uart_port` extends `uart_port` with clock handle, TX/RX DMA state, current RX DMA cursor (`pos`, `rx_buf_tail`), and per-SoC timeout metadata.
- `UART_NR_MAX` limits the static `sprd_port[]` console lookup array; driver-wide registration is reference-counted with `sprd_ports_num`.

Dependencies and integration:
- Uses serial core, DMA engine, Spreadtrum DMA flags (`linux/dma/sprd-dma.h`), OF platform probing, and clock framework.
- Probe path gets alias ID, clocks, MMIO resource, match data, IRQ, preallocates RX DMA buffer, registers the shared `uart_driver` on first port, and adds the port.
- Console/earlycon support both reuse the same register model; console uses the global `sprd_port[]`.

Key flow:
- Non-DMA RX path drains FIFO in `sprd_rx()` and uses `handle_lsr_errors()` for break/parity/frame/overrun accounting.
- DMA RX path uses a coherent circular buffer-like transfer region of size `SPRD_UART_RX_SIZE`, tracking progress via DMA residue in `sprd_uart_dma_irq()` and restarting transfers in `sprd_complete_rx_dma()`.
- DMA TX path maps the current linear head of the circular xmit FIFO, programs DMA with a burst capped at `SPRD_TX_FIFO_FULL`, advances xmit state on completion, and chains further transfers if data remains.
- `sprd_startup()` sets FIFO thresholds, clears FIFOs by polling, initializes DMA if possible, requests IRQ, configures flow-control/timeout thresholds, and enables interrupts.

Risks/quirks:
- DMA stop/completion math is subtle. For example `sprd_stop_tx_dma()` derives `trans_len` from DMA residue and `phys_addr`, which deserves scrutiny because residue is normally a byte count, not an address.
- Driver still uses `dmaengine_terminate_all()` in multiple places, which is older DMAengine API style and can be abrupt.
- `sprd_request_dma()` independently enables TX and RX DMA; mixed PIO/DMA modes are possible and the rest of the code branches accordingly.
- Clock initialization tolerates missing clocks for console survival, which means runtime behavior differs between console and non-console ports.

Study notes:
- This file is mainly about the DMA overlay and the two timeout-bit variants.
- Read `sprd_uart_dma_startup()`, `sprd_rx()`, `sprd_complete_rx_dma()`, and `sprd_complete_tx_dma()` together; they define most of the driver-specific behavior.
