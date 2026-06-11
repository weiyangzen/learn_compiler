# Research: sources/bpf-next/drivers/net/ethernet/toshiba/ps3_gelic_net.c

Source group: `group-002671-6a699aae842a`
Grouped report: `Docs/researches/groups/group-002671-6a699aae842a_research.md`

## `sources/bpf-next/drivers/net/ethernet/toshiba/ps3_gelic_net.c`
- Purpose: main PS3 Gelic Ethernet driver, bridging Linux `net_device`/NAPI/ethtool ops to PS3 LV1 hypervisor calls for DMA, interrupts, link state, VLAN tagging, WoL, and device probe/remove.
- Important symbols: `gelic_card_up/down()` manage shared card lifetime with `users`; `gelic_card_init_chain()/reset_chain()` build and recycle TX/RX descriptor rings; `gelic_descr_prepare_rx()/prepare_tx()` bind SKBs to DMA descriptors; `gelic_net_xmit()`, `gelic_net_poll()`, `gelic_card_interrupt()` are the core datapath/interrupt entry points.
- Dependencies: heavy use of PS3 firmware APIs (`lv1_net_*`, `ps3_*`), DMA mapping, NAPI/GRO, VLAN helpers, and shared definitions from `ps3_gelic_net.h`; wireless support is conditionally delegated to `ps3_gelic_wireless.c`.
- Integration role: probe allocates one `gelic_card`, initializes DMA descriptor memory, installs the IRQ status indicator/event port, registers the Ethernet netdev, and optionally adds the wireless child netdev; remove unwinds the same stack.
- Risks visible here: `gelic_net_poll_controller()` passes `netdev` to `gelic_card_interrupt()` even though the handler expects `struct gelic_card *`; `gelic_descr_set_tx_cmdstat()` leaves `dmac_cmd_status` unset for `CHECKSUM_PARTIAL` non-IPv4 packets; RX chain release unmaps with `descr->skb->len` although RX buffers were mapped at fixed frame size; probe error path calls `lv1_net_set_interrupt_status_indicator(bus_id(card), bus_id(card), ...)`, which looks inconsistent with every other `dev_id(card)` use; remove waits on `tx_timeout_task_counter` but no visible `wake_up()` is paired with the decrement.
- Study notes: the driver uses software-maintained circular lists whose hardware-visible linkage is selectively terminated with `next_descr_addr = 0`; VLAN handling is internal to the device, not Linux VLAN offload; queue flow control is driven by descriptor availability plus TX-completion interrupts.
