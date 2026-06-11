# Research: sources/bpf-next/drivers/usb/cdns3/cdns3-gadget.h

Source group: `group-003398-bd6298b1a645`
Grouped report: `Docs/researches/groups/group-003398-bd6298b1a645_research.md`

## `sources/bpf-next/drivers/usb/cdns3/cdns3-gadget.h`
- Purpose: device-mode register ABI, TRB format, endpoint/request/device data structures, flags, and gadget-side function prototypes.
- Important symbols/configuration:
  - `struct cdns3_usb_regs`: full MMIO layout used by gadget code.
  - Extensive register/bit macros for `USB_CONF`, `USB_STS`, `USB_CMD`, `EP_CFG`, `EP_CMD`, `EP_STS`, capabilities, and DMA AXI controls.
  - TRB definitions: `struct cdns3_trb`, `TRB_*` bitfields, ring sizes, `TRBS_PER_SEGMENT`, ISO/stream ring sizes.
  - Core runtime structs:
    - `struct cdns3_endpoint`: endpoint state, request lists, TRB ring, flags, cycle states, workaround state, stream state.
    - `struct cdns3_request`: usb_request wrapper with TRB span and aligned-buffer metadata.
    - `struct cdns3_device`: gadget instance, register base, EP array, setup/ZLP buffers, PM and control-state fields.
- Dependencies:
  - Linux gadget API, DMA direction API, kernel list/spinlock conventions.
- Integration role:
  - This header is the internal contract for `cdns3-gadget.c` and `cdns3-ep0.c`.
  - Register macros are effectively the device-mode hardware programming model.
- Risks:
  - Several macros appear typo-prone or malformed:
    - `USB_STS_TMODE_SEL` macro name uses `STS` though tied to `USB_CMD`.
    - `DEV_LST_*` macros reference `p` without declaring a parameter.
    - `select_ep_in/select_ep_out` macros also reference `p` instead of an argument.
  - Many flag bits in `cdns3_endpoint` and `cdns3_request` have cross-cutting meaning; bugs tend to be state-machine bugs rather than isolated logic errors.
- Study notes:
  - This is the best place to decode the opaque bit arithmetic in `cdns3-gadget.c`.
  - Start with `struct cdns3_endpoint` and `struct cdns3_request`; almost every runtime path mutates them.
