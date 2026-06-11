# Research: sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/pio.c

Source group: `group-001919-1e5c17198b28`
Grouped report: `Docs/researches/groups/group-001919-1e5c17198b28_research.md`

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/pio.c`
- Purpose: PIO backend for HCI transfers and IBIs.
- Important symbols/config: PIO register definitions, interrupt/status bit groups (`STAT_*`), `struct hci_pio_data`, `struct hci_pio_ibi_data`, exported ops `mipi_i3c_hci_pio`.
- Core logic: initialization derives FIFO thresholds from hardware-reported sizes, enables status reporting, and starts with only error IRQs armed. Queueing links `hci_xfer` objects into command/data/response lists; the IRQ handler incrementally services TX FIFO, RX FIFO, responses, and IBI data.
- RX/TX handling: TX and RX are word-oriented with explicit trailing-byte handling for endian safety; response processing may perform short-read fixups and even push over-read data forward into the next RX transfer with `hci_pio_push_to_next_rx()`.
- IBI handling: tracks segmented payloads, dynamically tunes IBI threshold interrupts, allocates generic IBI slots per device, drains and drops payloads on errors, and queues completed IBIs into the core.
- Risks/study notes: this is the most stateful part of the driver. Queue/list consistency, partial-word bookkeeping, and forced recovery in `hci_pio_err()` are the main areas to study when debugging corruption or stuck transfers.
