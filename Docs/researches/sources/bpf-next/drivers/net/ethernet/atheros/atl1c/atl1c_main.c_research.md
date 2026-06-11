# Research: sources/bpf-next/drivers/net/ethernet/atheros/atl1c/atl1c_main.c

Source group: `group-002396-08b0e7c92da5`
Grouped report: `Docs/researches/groups/group-002396-08b0e7c92da5_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1c/atl1c_main.c`
Purpose: full PCI/netdev driver: probe/remove, reset/init, ring allocation, NAPI RX/TX paths, interrupt handling, suspend/resume, multicast/VLAN/MTU, and transmit mapping/offloads.
Important symbols/configuration: PCI ID table, queue register map `atl1c_qregs`, `atl1c_probe/open/close/up/down`, ring setup/configure routines, `atl1c_intr`, `atl1c_clean_rx/tx`, and TSO/checksum/DMA mapping helpers. Dependencies span the entire kernel netdev stack plus `atl1c_hw.c` helpers.
Risks/study notes: this file contains several visible sharp edges: `atl1c_alloc_queues()` is a stub, `atl1c_init_ring_ptrs()` appears to index `buffer_info[i]` inside a `j` loop, descriptor parsing often ignores little-endian annotations, multi-RFD RX is explicitly unsupported, and `atl1c_open()` unconditionally calls `atl1c_free_irq()` on error even if IRQ setup never succeeded.
