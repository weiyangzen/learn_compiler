# Research: sources/bpf-next/drivers/tty/ipwireless/hardware.c

Source group: `group-003373-98b8a6bb7f1f`
Grouped report: `Docs/researches/groups/group-003373-98b8a6bb7f1f_research.md`

## `sources/bpf-next/drivers/tty/ipwireless/hardware.c`
- Purpose: low-level transport/interrupt engine for the IPWireless 3G PCMCIA card, handling framing, hardware-version differences, setup protocol, RX/TX scheduling, and control-line signaling.
- Important symbols/configuration: `struct ipw_hardware`, `struct ipw_tx_packet`, `struct ipw_rx_packet`, link-layer MTUs `LL_MTU_V1`/`LL_MTU_V2`, priority queues `PRIO_SETUP`/`CTRL`/`DATA`, hardware register maps for V1 and V2/V3, setup-state timer `setup_timer`.
- Dependencies: interacts with `setup_protocol.h` message types, `network.h` callbacks, `main.h` state, IRQ/tasklet/workqueue/timer infrastructure, and I/O port / memory-mapped register accessors.
- Integration role: exports creation/init/free routines, IRQ handler, packet send path, DTR/RTS control, and network association; tasklet handles fast TX/RX hardware servicing while workqueue `ipw_receive_data_work` hands completed packets to upper layers in sleepable context.
- Risks and study notes: concurrency is split across spinlocks, tasklet, workqueue, and timer; receive assembly and RX pool reuse are performance-sensitive and easy to race conceptually; V2/V3 startup and interrupt handling have multiple fallbacks (`memreg_tx_new` vs `old`, serial-number detection, reboot/setup message handling); backpressure only blocks DATA processing via `rx_bytes_queued`.
