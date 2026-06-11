# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_main.h

Source group: `group-002426-c39d5d394b2f`
Grouped report: `Docs/researches/groups/group-002426-c39d5d394b2f_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_main.h`
- Purpose: common LiquidIO driver header for shared helpers, buffer-free metadata, PCI BAR mapping, soft-command wait logic, and alignment macros.
- Important symbols: `struct octnet_buf_free_info` is the per-transmit completion context tying SKB/gather/DMA/soft-command together; `wait_for_sc_completion_timeout()` is the synchronous wait helper for firmware responses; `octeon_map_pci_barx()` / `octeon_unmap_pci_barx()` wrap BAR request/release + `ioremap`.
- Dependencies/integration: used broadly by request manager, NIC control path, and device setup; depends on PCI, MMIO, completions, and `struct octeon_device` internals such as `mmio[]`.
- Concurrency/lifetime: `wait_for_sc_completion_timeout()` sets `caller_is_done` on timeout/interruption to hand ownership back to response-management cleanup, avoiding double-free races between waiter and async completion path.
- Risks: BAR helpers use `baridx * 2` resource numbering, matching device layout assumptions; a mismatch with platform BAR numbering would mis-map resources. Soft-command wait logic depends on `sc_status` being updated by response-manager code before completion.
- Study notes: the comments above `wait_for_sc_completion_timeout()` are important design documentation for the done/zombie soft-command lists.
