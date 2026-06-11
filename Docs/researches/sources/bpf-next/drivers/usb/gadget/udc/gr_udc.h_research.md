# Research: sources/bpf-next/drivers/usb/gadget/udc/gr_udc.h

Source group: `group-003425-475682b3b8e9`
Grouped report: `Docs/researches/groups/group-003425-475682b3b8e9_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/gr_udc.h`
- Purpose: hardware definitions and private data structures for the GRUSBDC driver, covering endpoint/control/status registers, DMA descriptor format, endpoint/request/controller structs, and endpoint-state enums.
- Important symbols/configuration: `struct gr_regs` and `struct gr_epregs` define the MMIO layout; `GR_EPCTRL_*`, `GR_DMACTRL_*`, `GR_EPSTAT_*`, `GR_CONTROL_*`, and `GR_STATUS_*` are the key register bitfields; `struct gr_dma_desc` is the controller-consumed descriptor format.
- ABI/binary-tooling relevance: the first three words of `struct gr_dma_desc` are the hardware DMA ABI, while `paddr` and `next_desc` are software-only metadata. `GR_MAXEP` fixes the maximum endpoint count per direction at 16, and `MAX_CTRL_PL_SIZE` fixes ep0 payload assumptions.
- Integration role: `struct gr_ep` carries queue state, per-endpoint bounce buffer, hardware-register pointer, and halt/wedge flags; `struct gr_request` stores descriptor-chain state plus setup/odd-tail metadata; `struct gr_udc` owns both endpoint banks, IRQ bookkeeping, and gadget-visible state.
- Risks/study notes: register endianness is not encoded in the structs themselves, so callers must consistently use the big-endian accessor macros from the C file; the descriptor control bits differ for IN vs OUT and are central to understanding why OUT descriptors are enabled incrementally while IN descriptors are pre-enabled.
