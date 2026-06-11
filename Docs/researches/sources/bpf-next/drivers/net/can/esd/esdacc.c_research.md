# Research: sources/bpf-next/drivers/net/can/esd/esdacc.c

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/esd/esdacc.c`
Shared esdACC controller implementation: reset-mode transitions, TX FIFO writes, timestamp conversion, overview/core initialization, open/close/start_xmit, berr-counter/mode/bittiming callbacks, and DMA bus-master interrupt message handling for RX/TX done, TX abort, overrun, bus errors, and error-state changes. Key integration points are `acc_open()`, `acc_close()`, `acc_start_xmit()`, `acc_set_bittiming()`, and `acc_card_interrupt()`, which translate FPGA DMA message rings into SocketCAN RX/echo/error behavior. Dependencies are the register/message layout in `esdacc.h`, big-endian MMIO accessors, DMA-coherent message buffers, and CAN core helpers like `can_change_state()` and `can_bus_off()`. Study note: this driver is message-ring driven rather than directly interrupt-register driven, and timestamp handling assumes the fixed 80 MHz hardware frequency accepted earlier by the PCI wrapper.
