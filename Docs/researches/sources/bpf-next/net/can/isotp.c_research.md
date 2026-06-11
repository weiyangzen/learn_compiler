# Research: sources/bpf-next/net/can/isotp.c

Source group: `group-004042-c7f63514cc86`
Grouped report: `Docs/researches/groups/group-004042-c7f63514cc86_research.md`

## `sources/bpf-next/net/can/isotp.c`
- Purpose: ISO 15765-2 transport protocol socket implementation (`CAN_ISOTP`, alias `can-proto-6`) over CAN/CAN FD, including segmentation, reassembly, flow control, padding checks, half duplex, and broadcast modes.
- Important symbols/config: `max_pdu_size` module param caps dynamically enlarged PDU buffers; transport states are `ISOTP_IDLE`, `ISOTP_WAIT_FIRST_FC`, `ISOTP_WAIT_FC`, `ISOTP_WAIT_DATA`, `ISOTP_SENDING`, `ISOTP_SHUTDOWN`. `struct tpcon` holds per-direction buffer/state; `struct isotp_sock` owns timers, protocol options, low-level CAN parameters, and RX/TX state machines.
- RX state machine: `isotp_rcv()` decodes PCI type and dispatches to `isotp_rcv_sf()`, `isotp_rcv_ff()`, `isotp_rcv_cf()`, or `isotp_rcv_fc()`. It enforces MTU match, optional extended addressing, optional padding validation, SN checking, RX timeout handling, and dynamic buffer growth up to `max_pdu_size`.
- TX state machine: `isotp_sendmsg()` serializes a whole PDU into SF or FF+CF sequence, waits for idle state, prepares first skb, sets echo/FC timers, and optionally blocks until transmission completes (`CAN_ISOTP_WAIT_TX_DONE`). `isotp_send_cframe()`, `isotp_create_fframe()`, `isotp_rcv_echo()`, and timers coordinate paced CF transmission and echo-based progress.
- Options/configuration: `setsockopt` supports `CAN_ISOTP_OPTS`, flow control parameters, forced STmin values, and low-level link-layer options (`struct can_isotp_ll_options`). Broadcast flags are normalized so SF broadcast wins over CF broadcast if both are requested.
- Integration/deps: uses PF_CAN core RX registration for `rxid` and `txid` echo, hrtimers for FC/echo/inter-frame timing, netdevice notifier cleanup, and `can_send()` loopback behavior for protocol progress.
- Risks/study notes: concurrency is mostly socket lock plus a dedicated `rx_lock` around frame reception to defend against state inconsistency. Static inline helpers `padlen`, `check_pad`, and `check_optimized` embody protocol compliance rules and are worth tracing first. Buffer growth swaps `buf` pointers without freeing old dynamic buffers until destruction.
