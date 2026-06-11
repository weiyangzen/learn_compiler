# Research: sources/bpf-next/drivers/usb/gadget/udc/atmel_usba_udc.h

Source group: `group-003422-4f506cbf6f7c`
Grouped report: `Docs/researches/groups/group-003422-4f506cbf6f7c_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/atmel_usba_udc.h`
- Purpose: shared hardware definitions and driver-private structure layout for the USBA UDC driver.
- Important symbols: register offsets (`USBA_*`), bitfield helpers `USBA_BF/USBA_BFEXT/USBA_BFINS`, endpoint/DMA access macros, control-state enum `enum usba_ctrl_state`, and core objects `struct usba_ep`, `struct usba_request`, `struct usba_udc`.
- ABI/tooling relevance: this header defines the encoded register interface for endpoint config, endpoint status, DMA control/status, suspend/reset/wakeup interrupts, and FIFO addressing. Any tooling that decodes controller state needs these constants.
- Dependencies: Linux gadget framework, GPIO descriptors, clocks, regmap, and platform device infrastructure.
- Integration role: `atmel_usba_udc.c` uses these layouts for debugfs snapshots, endpoint matching, DMA bookkeeping, VBUS state, and errata hooks.
- Risks/study notes: `DEBUG_LEVEL` is compile-time fixed to `DBG_ERR`; `struct usba_dma_desc` exists but visible code mostly uses single-buffer DMA control rather than linked descriptors; macro `ep_is_idle(ep)` references `EP_STATE_IDLE`, which is not defined in the visible enum and looks stale/unused.
