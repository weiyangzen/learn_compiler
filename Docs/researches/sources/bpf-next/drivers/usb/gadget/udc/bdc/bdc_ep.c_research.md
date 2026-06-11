# Research: sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_ep.c

Source group: `group-003423-c0a6aeb18bf6`
Grouped report: `Docs/researches/groups/group-003423-c0a6aeb18bf6_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_ep.c`
- Purpose: endpoint implementation for BDC, including BD-list allocation/chaining, request queueing/dequeueing, ep0 request handling, transfer completion processing, and gadget `usb_ep_ops`.
- Important symbols: BD-ring helpers (`ep_bd_list_alloc/free`, `bd_available_ep`, `setup_bd_list_xfr`, `bdc_queue_xfr`); completion path `handle_xsr_succ_status`; ep0 handlers `bdc_xsf_ep0_*`, `handle_control_request`; endpoint ops `bdc_gadget_ep_*`; endpoint creation `init_ep`, `bdc_init_ep`.
- Dependencies: command layer (`bdc_cmd.h`), debug helpers, gadget core, DMA mapping, USB control request definitions.
- Integration role: this is the main policy/queueing layer. It converts `usb_request`s into chained BDs, updates software ring indices, interprets status reports, and handles standard control requests before optionally delegating to gadget drivers.
- Risks: BD arithmetic is subtle due to chained tables and ring wrap; ep0 logic mixes hardware-assisted request handling with software delegation; `ep_dequeue()` depends on reading hardware dequeue pointers and mutating in-flight BDs or issuing `BLA`, which is error-prone under disconnect/reset.
- Study notes: separate the two big concerns: non-ep0 data-plane ring management, and ep0 protocol machine. Also note the hardware numbering convention: ep0 is index `1`, not `0`.
