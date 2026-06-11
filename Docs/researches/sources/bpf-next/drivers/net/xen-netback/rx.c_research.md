# Research: sources/bpf-next/drivers/net/xen-netback/rx.c

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/net/xen-netback/rx.c`
- Purpose: backend transmit-to-guest path. It manages the internal RX queue of SKBs awaiting frontend slots, copies packet data into frontend grants, emits extra-info slots, and runs the guest-RX kthread with stall/timeout handling.
- Important symbols: `xenvif_rx_queue_tail()/xenvif_rx_dequeue()`, `xenvif_rx_ring_slots_available()`, `xenvif_rx_skb()`, `xenvif_rx_copy_add()/flush()`, `xenvif_have_rx_work()`, `xenvif_kthread_guest_rx()`, `xenvif_queue_carrier_off()/on()`.
- Integration/risk/study notes: `interface.c:xenvif_start_xmit()` feeds this queue; `xenbus.c`/`interface.c` start the RX kthread. Behavior depends on `queue->rx_slots_needed`, packet expiry timestamps, and `stall_timeout`; a slow or non-responsive frontend can force carrier drop. Study the packet slot accounting carefully because GSO, XDP headroom, and hash metadata each consume extra ring entries.
