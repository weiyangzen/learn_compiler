# Research: sources/bpf-next/drivers/usb/cdns3/cdnsp-mem.c

Source group: `group-003399-aed1088a57a0`
Grouped report: `Docs/researches/groups/group-003399-aed1088a57a0_research.md`

## `sources/bpf-next/drivers/usb/cdns3/cdnsp-mem.c`
- Purpose: allocates and tears down controller memory structures: rings, segments, stream context arrays, device/input/output contexts, ERST, and port discovery from extended capabilities.
- Important symbols/config: segment/ring helpers (`cdnsp_segment_alloc()`, `cdnsp_link_segments()`, `cdnsp_ring_alloc()`, `cdnsp_ring_expansion()`), stream mapping (`cdnsp_alloc_stream_info()`, radix-tree segment mapping), context accessors (`cdnsp_get_input_control_ctx()`, `cdnsp_get_slot_ctx()`, `cdnsp_get_ep_ctx()`), endpoint setup (`cdnsp_endpoint_init()`), and global init/cleanup (`cdnsp_mem_init()`, `cdnsp_mem_cleanup()`).
- Dependencies: DMA pools/coherent allocation, radix tree APIs, USB endpoint descriptor helpers, and controller metadata from `cdnsp-gadget.h`.
- Integration role: provides the backing memory and address mapping that command and transfer logic assume. It also discovers USB2/USB3 port register blocks from extended caps and prepares the private device context for slot/addressing commands.
- Risks: stream support depends on radix-tree address mapping from TRB DMA to ring; any mismatch breaks event-to-stream resolution. Bounce-buffer alignment logic is optimized but tricky, especially around segment boundaries and IN/OUT DMA directions. Cleanup paths must unwind partially initialized rings/contexts correctly.
- Study notes: two key themes are visible here: the xHCI-like ring topology, and Cadence-specific port/capability discovery. `cdnsp_endpoint_init()` is the best single function for understanding how endpoint descriptors become hardware endpoint contexts.
