# Research: sources/bpf-next/drivers/net/ethernet/amd/sun3lance.c

Source group: `group-002387-b06b1ce4deaf`
Grouped report: `Docs/researches/groups/group-002387-b06b1ce4deaf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/sun3lance.c`
Sun3/Sun3x onboard LANCE driver using fixed OBIO address/IRQ, a DVMA-backed shared-memory layout (`struct lance_memory`), and a simple interrupt-driven Tx/Rx path without NAPI. Important pieces are `lance_probe`, `lance_open`, `lance_init_ring`, `lance_start_xmit`, `lance_interrupt`, `lance_rx`, and `set_multicast_list`; dependencies are Sun3 PROM/DVMA/MMU headers and legacy `net_device_stats` updates. Visible risks/study notes: resource ownership is rough by modern standards (`request_irq` in probe, no matching `free_irq` or `dvma_free` in module exit, explicit “XXX - leak?” comment), multicast handling falls back to effectively broad reception, and `set_bit(__LINK_STATE_PRESENT, ...)` is called as a noted kludge.
