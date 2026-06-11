# Research: sources/bpf-next/drivers/net/ethernet/rocker/rocker_main.c

Source group: `group-002634-11f2744ff1c7`
Grouped report: `Docs/researches/groups/group-002634-11f2744ff1c7_research.md`

## `sources/bpf-next/drivers/net/ethernet/rocker/rocker_main.c`
- Purpose: core PCI/netdev driver for the Rocker switch. It owns device probe/remove, MMIO register tests, MSI-X setup, DMA rings, command/event transport, netdev operations, NAPI, switchdev/FIB/notifier plumbing, and dispatch into a “world” implementation.
- Important symbols: `struct rocker_wait`, DMA ring helpers (`rocker_desc_*`, `rocker_dma_ring_*`), command path `rocker_cmd_exec()`, event handlers (`rocker_event_*`), per-port lifecycle (`rocker_port_open/stop/xmit`), world dispatch table `rocker_world_ops[]`, PCI entrypoints `rocker_probe()` / `rocker_remove()`.
- Dependencies: Linux PCI/DMA/MSI-X APIs, NAPI/netdev/switchdev/FIB notifier infrastructure, and Rocker-local ABI from `rocker_hw.h`, `rocker.h`, `rocker_tlv.h`. Most hardware interaction is via register offsets/macros and TLV-encoded command/event payloads.
- Integration role: this file is the control-plane hub. It exposes ports as Linux netdevices, translates control operations into Rocker TLV commands, feeds asynchronous events back into carrier/FDB logic, and delegates switching behavior to `rocker_ofdpa_ops`.
- Risks: `rocker_wait_event_timeout()` ignores its `timeout` argument and always waits `HZ / 10`; `rocker_dma_rings_fini()` frees `event_ring` buffers with `DMA_BIDIRECTIONAL` after allocating them as `DMA_FROM_DEVICE`; `rocker_port_change_mtu()` updates `dev->mtu` before the hardware command succeeds and does not restore on failure; the TX path linearizes only when frag count exceeds `ROCKER_TX_FRAGS_MAX`, so TLV space pressure still falls through to drop/error handling.
- Study notes: follow the ring ownership protocol first (`head`, `tail`, gen bit, credits), then `rocker_cmd_exec()` for synchronous command semantics, then world callbacks for bridge/FDB/FIB behavior. The driver assumes all ports share one hardware “mode/world”.
