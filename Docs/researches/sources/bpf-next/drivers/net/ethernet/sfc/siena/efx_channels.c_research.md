# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/efx_channels.c

Source group: `group-002644-fde9f5f5b6d7`
Grouped report: `Docs/researches/groups/group-002644-fde9f5f5b6d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/efx_channels.c`
- Purpose: owns interrupt-mode selection, channel topology, event queue lifecycle, NAPI processing, XDP TX queue mapping, and channel reallocation.
- Important symbols: global tunables `efx_siena_interrupt_mode`, `efx_siena_rss_cpus`, adaptive IRQ thresholds; core functions `efx_siena_probe_interrupts()`, `efx_allocate_msix_channels()`, `efx_siena_set_channels()`, `efx_siena_realloc_channels()`, `efx_poll()`.
- Dependencies: interacts with PCI MSI/MSI-X APIs, topology/CPU masks, NAPI, RX/TX queue code, MCDI mode switching, SR-IOV sizing, and NIC-specific eventq operations.
- Integration role: translates system resources plus module params into concrete RX/TX/XDP channel layout, then drives per-channel event processing and interrupt affinity at runtime.
- Risks: resource accounting for MSI-X vectors, VIs, XDP event queues, and shared vs dedicated TX queues is subtle; reallocation clones channel state and swaps pointers, so rollback correctness matters; adaptive moderation updates only on RX channels after 1000 IRQs.
- Study notes: split the file into four concerns: interrupt allocation, channel object management, start/stop paths, and NAPI/event processing. `efx_set_xdp_channels()` is the key mapping function for understanding queue numbering.
