# Research: sources/bpf-next/drivers/net/can/mscan/mscan.c

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/mscan/mscan.c`
Purpose: generic MSCAN controller implementation covering mode changes, Tx ring management across three hardware mailboxes, Rx/error-frame extraction, NAPI polling, ISR handling, bittiming, and open/close/register helpers. Important symbols are `mscan_set_mode()`, `mscan_start()/restart()`, `mscan_start_xmit()`, `mscan_get_rx_frame()/mscan_get_err_frame()`, `mscan_rx_poll()`, `mscan_isr()`, and the public `alloc_mscandev()/register_mscandev()`; dependencies are the register layout/macros in `mscan.h` plus standard SocketCAN/NAPI/clk APIs. Integration role: this is the reusable controller core used by the MPC5xxx wrapper. Risks: hardware ordering/priority quirks in the 3-mailbox Tx path, state transitions during bus-off recovery, and the comment-marked abort path suggest fragile legacy behavior; there is also an obvious stray `#` in a comment line that looks suspicious in the provided snippet. Study note: the mailbox priority and `tx_head` list logic are the main nontrivial parts.
