# Research: sources/bpf-next/drivers/usb/gadget/udc/aspeed-vhub/vhub.h

Source group: `group-003422-4f506cbf6f7c`
Grouped report: `Docs/researches/groups/group-003422-4f506cbf6f7c_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/aspeed-vhub/vhub.h`
- Purpose: central hardware/software contract for the Aspeed vHub driver family: MMIO register map, bitfields, DMA descriptor layout, per-endpoint/device/hub data structures, debug macros, and shared function prototypes.
- Important symbols: register definitions for root hub, per-device EP0, and generic EP DMA (`AST_VHUB_*`, `VHUB_*`); core objects `struct ast_vhub`, `struct ast_vhub_dev`, `struct ast_vhub_ep`, `struct ast_vhub_req`; request result enum `enum std_req_rc`.
- ABI/tooling relevance: the bitfield macros encode the binary interface to the controller, especially DMA ring pointer fields, endpoint config fields, hub IRQ masks, and descriptor word layout (`VHUB_DSC1_IN_*`).
- Dependencies: Linux USB core types (`usb_gadget`, `usb_request`, descriptors), workqueues, DMA APIs, and platform resources; the header also defines cross-file entry points for `core.c`, `ep0.c`, `hub.c`, `dev.c`, and `epn.c`.
- Integration role: all three Aspeed vHub source files depend on this header for shared state layout, so changes here affect lock assumptions, DMA ownership, and register programming across the driver.
- Risks/study notes: `vhub_dma_workaround()` is critical and hardware-specific, forcing an ordering read before MMIO kicks; comments document assumptions such as descriptor count choices and EP0 register similarity; several functions are only prototyped here, so behavior of completion/reset helpers must be checked in their implementation files before refactoring.
