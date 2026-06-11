# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/qca_uart.c

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/qca_uart.c`
Purpose: serdev/UART variant of the QCA7000 Ethernet transport using the same framing but without SPI register protocol or sync state machine. Important symbols are `struct qcauart`, serdev callbacks `qca_tty_receive()`/`qca_tty_wakeup()`, deferred transmitter `qcauart_transmit()`, netdev ops, and `qca_uart_probe()`. Dependencies are serdev, netdev, OF MAC/speed properties, and the shared framing helpers. Risks/study notes: TX is single-buffered with `tx_left`/`tx_head`, so queueing depth is minimal; RX allocates a new skb after each decoded frame and drops on allocation failure.
