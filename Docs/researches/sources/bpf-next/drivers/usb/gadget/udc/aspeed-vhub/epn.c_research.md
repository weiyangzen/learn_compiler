# Research: sources/bpf-next/drivers/usb/gadget/udc/aspeed-vhub/epn.c

Source group: `group-003422-4f506cbf6f7c`
Grouped report: `Docs/researches/groups/group-003422-4f506cbf6f7c_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/aspeed-vhub/epn.c`
- Purpose: implements non-EP0 endpoint lifecycle for the Aspeed vHub gadget driver: enable/disable, queue/dequeue, DMA kick/ack handling, stall/wedge control, and endpoint allocation from the shared endpoint pool.
- Important symbols: `ast_vhub_epn_kick()` and `ast_vhub_epn_handle_ack()` are the single-stage DMA path; `ast_vhub_epn_kick_desc()` and `ast_vhub_epn_handle_ack_desc()` are the descriptor-ring path; `ast_vhub_stop_active_req()` forcibly stops DMA and optionally restarts the endpoint; `ast_vhub_epn_ops` exposes the gadget API.
- Configuration and constraints: descriptor mode is enabled only for IN endpoints when `ep->epn.descs` exists; single-stage DMA requires aligned buffers or size constraints, otherwise the code falls back to the coherent staging buffer `ep->buf`; `chunk_max` is derived from maxpacket and capped to the hardware descriptor limit.
- Dependencies: tightly coupled to `vhub.h` register definitions/macros, Linux gadget APIs (`usb_ep_ops`, request mapping), coherent DMA allocation, and helper routines declared in `vhub.h` such as `ast_vhub_done()`, `ast_vhub_nuke()`, and `vhub_dma_workaround()`.
- Integration role: this is the data-plane engine for downstream gadget endpoints behind the virtual hub; `hub.c`/EP0 handle control requests, while this file handles bulk/int/iso traffic for allocated EPn instances.
- Risks: descriptor mode explicitly assumes at most one request occupies the ring at a time; dequeue/completion paths rely on `ast_vhub_done()` dropping and reacquiring the shared lock; OUT single-stage DMA avoids direct DMA unless request length is packet-multiple to prevent controller overrun; stop/reset paths only poll for 1000 usec before warning.
