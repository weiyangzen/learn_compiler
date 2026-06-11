# Research: sources/bpf-next/include/linux/dma/k3-udma-glue.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma/k3-udma-glue.h`
Purpose: high-level glue API around TI K3 UDMA TX/RX channels, rings, flows, and CPPI5 descriptor handling.

Important symbols: `struct k3_udma_glue_tx_channel_cfg`, opaque TX/RX channel types, the TX request/push/pop/enable/disable/reset helpers, the RX flow/channel config structs, request/release/enable/disable/push/pop/reset functions, and DMA<->CPPI5 address translation helpers. Dependencies include K3 ring accelerator APIs, CPPI5 descriptors, device tree nodes, DMA addresses, and TI-specific ring/flow semantics.

Integration role: client drivers ask the glue layer for named or thread-bound TX/RX channels, configure flows/rings, then push and reclaim host descriptors through a more ergonomic interface than raw UDMA programming. Risks: the interface is broad and highly stateful; remote RX channels, flow ID allocation rules, teardown synchronization, and per-flow IRQ handling must all be matched carefully.

Study notes: this header is one of the denser TI integration surfaces; understanding TX vs RX ownership, ring IDs, and flow indexing is necessary before tracing call sites.
