# Research: sources/bpf-next/net/can/bcm.c

Source group: `group-004042-c7f63514cc86`
Grouped report: `Docs/researches/groups/group-004042-c7f63514cc86_research.md`

## `sources/bpf-next/net/can/bcm.c`
- Purpose: CAN Broadcast Manager protocol (`CAN_BCM`, alias `can-proto-2`). It provides userspace-controlled TX scheduling, RX content filtering/change detection, throttling, timeouts, and procfs introspection.
- Important symbols/config: `struct bcm_op` is the central operation object for RX/TX jobs; `struct bcm_sock` stores bound interface, operation lists, drop stats, notifier membership, and optional proc entry. Macros like `MAX_NFRAMES`, `REGMASK()`, `CFSIZ()` and private RX flag bits define protocol limits and frame handling.
- TX path: `bcm_tx_setup()` creates or updates cyclic send jobs, stores CAN/CAN FD frames, configures timers (`ival1`, `ival2`, `count`), and uses `bcm_can_tx()` plus `bcm_tx_timeout_handler()` to transmit and optionally emit `TX_EXPIRED`. `bcm_tx_send()` handles one-shot sends.
- RX path: `bcm_rx_setup()` registers `bcm_rx_handler()` through `can_rx_register()`. RX logic supports simple filters, multiplexed comparisons, RTR auto-replies, timeout watchdogs, and throttled `RX_CHANGED` delivery using `last_frames`, `bcm_rx_cmp_to_index()`, and `bcm_rx_thr_handler()`.
- Userspace interface: `bcm_sendmsg()` interprets BCM opcodes (`TX_SETUP`, `RX_SETUP`, `*_DELETE`, `*_READ`, `TX_SEND`); `bcm_recvmsg()` returns queued `bcm_msg_head + frames`, address info via `skb->cb`, and internal traffic flags via out-of-band `MSG_DONTROUTE`/`MSG_CONFIRM`.
- Integration/deps: depends heavily on PF_CAN core (`can_send`, `can_rx_register`, `can_rx_unregister`), hrtimers, procfs, and netdevice notifiers. `bcm_notifier()` cleans up registrations and reports `ENODEV`/`ENETDOWN` to affected sockets.
- Risks/study notes: code mixes list traversal, timers, notifier-driven teardown, and RCU-delayed frees. Updates that increase `nframes` are intentionally rejected (`-E2BIG`) to avoid realloc/locking complexity. `get_u64()` assumes 8-byte aligned access based on caller guarantees.
