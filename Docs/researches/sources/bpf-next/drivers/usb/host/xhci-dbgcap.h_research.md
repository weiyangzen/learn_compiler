# Research: sources/bpf-next/drivers/usb/host/xhci-dbgcap.h

Source group: `group-003438-9fed31bf12f6`
Grouped report: `Docs/researches/groups/group-003438-9fed31bf12f6_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-dbgcap.h`
- Purpose: declares the DbC MMIO register layout, software state structures, constants, and public entry points.
- Important symbols/config: `struct dbc_regs`, `struct dbc_info_context`, `struct xhci_dbc`, `struct dbc_request`, `enum dbc_state`, `DBC_CTRL_*`, `DBC_PORTSC_*`, `DBC_PROTOCOL`, default VID/PID/device revision, and `dbc_ep_dma_direction()`.
- Dependencies: Linux TTY/kfifo headers, xHCI types from surrounding headers, and `CONFIG_USB_XHCI_DBGCAP` for stub-vs-real API exposure.
- Integration role: this is the ABI contract between the DbC core and the TTY glue; it also encodes the exact register/descriptor format written to hardware.
- Risks/study notes: `BULK_OUT == 0` / `BULK_IN == 1` is baked into endpoint arrays and DMA direction; descriptor/string length macros matter for hardware-visible layout; many helpers are thin bitfield encoders, so spec alignment matters more than local readability.
