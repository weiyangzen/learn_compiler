# Research: sources/bpf-next/drivers/w1/masters/w1-uart.c

Source group: `group-003511-821960f945a0`
Grouped report: `Docs/researches/groups/group-003511-821960f945a0_research.md`

## `sources/bpf-next/drivers/w1/masters/w1-uart.c`
Purpose: implements a W1 master on top of `serdev`, encoding reset and bit timings as UART frames at selected baud rates. Important pieces are `w1_uart_set_config()` (derives valid low pulse widths and sample windows), `w1_uart_serdev_tx_rx()` (single-byte synchronous exchange guarded by completion/mutex), and the `w1_bus_master` callbacks `reset_bus` and `touch_bit`. Dependencies are OF properties (`reset-bps`, `write-0-bps`, `write-1-bps`), serdev client ops, and W1 core registration. Integration role: a timing-sensitive transport bridge for systems with only UART access to the bus. Risk/study note: receive handling assumes exactly one returned byte and treats mutex contention in RX state as fatal; timing validity hinges on actual baud rates returned by the UART driver.
