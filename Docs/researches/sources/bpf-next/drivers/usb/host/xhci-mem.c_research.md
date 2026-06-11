# Research: sources/bpf-next/drivers/usb/host/xhci-mem.c

Source group: `group-003438-9fed31bf12f6`
Grouped report: `Docs/researches/groups/group-003438-9fed31bf12f6_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-mem.c`
- Purpose: allocates and frees core xHCI memory objects: TRB rings, contexts, stream arrays, interrupters/event rings, scratchpads, virtual devices, and root-hub port metadata.
- Important symbols: `xhci_ring_alloc()`/`xhci_ring_free()`/`xhci_ring_expansion()`, `xhci_alloc_virt_device()`, `xhci_setup_addressable_virt_dev()`, `xhci_endpoint_init()`, stream allocation/mapping helpers, `xhci_setup_port_arrays()`, and `xhci_mem_init()`/`xhci_mem_cleanup()`.
- Dependencies: DMA pools/coherent memory, radix tree stream mapping, USB endpoint descriptors, debugfs slot teardown, extended protocol capability parsing, and many xHCI quirk flags.
- Integration role: foundational allocator/bootstrap for the whole driver; higher layers assume these objects encode the hardware-visible topology correctly.
- Risks/study notes: failure unwinds are deep and cross many ownership domains; stream-to-TRB mapping depends on segment DMA alignment and radix-tree keys; duplicate port protocol entries and vendor quirks are normalized here; best reading order is ring primitives, then contexts/streams, then port arrays, then `xhci_mem_init()`.
