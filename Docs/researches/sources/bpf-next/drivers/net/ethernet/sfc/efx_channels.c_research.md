# Research: sources/bpf-next/drivers/net/ethernet/sfc/efx_channels.c

Source group: `group-002637-e2bd55975c64`
Grouped report: `Docs/researches/groups/group-002637-e2bd55975c64_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/efx_channels.c`
- Purpose: channel, interrupt, event queue, NAPI, and datapath queue-allocation logic shared across the driver.
- Key symbols: `efx_probe_interrupts()` chooses MSI-X/MSI/legacy and sizes RX/TX/XDP channels; `efx_allocate_msix_channels()` models resource pressure; `efx_probe_eventq()` / `init/start/stop/fini/remove_eventq()` manage event queues; `efx_probe_channels()` / `remove_channels()` manage per-channel resources; `efx_realloc_channels()` resizes rings; `efx_poll()` runs NAPI and adaptive IRQ moderation.
- Dependencies: relies on PCI IRQ APIs, queue helpers from RX/TX common code, NIC eventq hooks, XDP queue mapping, and optional RFS acceleration.
- Integration role: this is the runtime datapath scheduler and queue topology manager used by probe, reset, ethtool ring resizing, and open/close flows.
- Risks: resource accounting for MSI-X, XDP queues, separate TX channels, and extra channels is subtle; channel reallocation temporarily swaps cloned channel objects and must preserve special channels like PTP; NAPI completion and IRQ moderation depend on correct ordering.
- Study notes: the key abstractions are `channel` as an event/NAPI context and `tx_queue`/`rx_queue` as DMA rings attached to it. Understanding `efx_set_xdp_channels()` helps explain queue numbering elsewhere.
