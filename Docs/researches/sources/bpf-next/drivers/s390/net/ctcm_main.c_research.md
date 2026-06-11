# Research: sources/bpf-next/drivers/s390/net/ctcm_main.c

Source group: `group-003161-8ed149032bf6`
Grouped report: `Docs/researches/groups/group-003161-8ed149032bf6_research.md`

## `sources/bpf-next/drivers/s390/net/ctcm_main.c`
- Purpose: main driver implementation for classic CTC and MPC variants: device setup/teardown, channel allocation, interrupt dispatch, skb transmit/receive framing, netdevice ops, and module registration.
- Important symbols: `ctcm_unpack_skb()` parses classic CTC block format and emits packets with `netif_rx()`; `ctcm_ch_alloc_buffer()` and `ctcm_checkalloc_buffer()` manage DMA-capable transfer skbs bound to CCW slots; `ctcm_transmit_skb()` and `ctcmpc_transmit_skb()` build classic and MPC wire formats and start CCW programs; `ctcm_irq_handler()` converts IRB status into FSM events; `add_channel()` constructs per-channel CCW programs and FSM instances; `ctcm_new_device()` binds channels into a netdevice; `ctcm_init()/ctcm_exit()` register the ccw/ccwgroup drivers.
- Important configuration: classic CTC uses `LL_HEADER_LENGTH + 2` framing; MPC uses `TH_HEADER_LENGTH + PDU_HEADER_LENGTH`; MTU validation in `ctcm_change_mtu()` depends on protocol and current buffer size; MPC path uses `MPC_BUFSIZE_DEFAULT`, classic path uses `CTCM_BUFSIZE_DEFAULT`.
- Dependencies: consumes FSM definitions from `ctcm_fsms.h`, structures/helpers from `ctcm_main.h`, and MPC group support from `ctcm_mpc.c`; deeply tied to s390 CCW infrastructure, normalized CDA/IDAL handling, `net_device` API, tasklets, and ccwgroup lifecycle.
- Integration role: this is the driver hub. Sysfs mutates `ctcm_priv`; IRQs feed channel FSMs; FSM actions call back into helpers declared here; netdev ops expose the driver to the networking stack; ccwgroup setup wires s390 devices into netdevices.
- Risks: buffer ownership is intricate, especially around fallback copies when IDAL setup fails or skb memory crosses 2G; `channel_get()`/`channel_remove()` rely on a global linked list and in-use flags rather than a more local ownership model; teardown/error paths interleave netdevice unregister, FSM free, offline transitions, and channel list cleanup, so ordering bugs would be costly.
- Study notes: the most useful path to trace is `ctcm_tx()` or `ctcmpc_tx()` -> `*_transmit_skb()` -> completion event in `ctcm_fsms.c`, then separately `ctcm_irq_handler()` -> `fsm_event()` -> RX or recovery action.
