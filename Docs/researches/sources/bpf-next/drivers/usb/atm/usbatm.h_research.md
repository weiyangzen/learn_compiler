# Research: sources/bpf-next/drivers/usb/atm/usbatm.h

Source group: `group-003397-2040a6d3d30d`
Grouped report: `Docs/researches/groups/group-003397-2040a6d3d30d_research.md`

## `sources/bpf-next/drivers/usb/atm/usbatm.h`
- Purpose: public interface for USB ATM mini-drivers and shared core state.
- Important symbols: `UDSL_SKIP_HEAVY_INIT`, `UDSL_USE_ISOC`, `UDSL_IGNORE_EILSEQ`; `struct usbatm_driver`, `struct usbatm_channel`, `struct usbatm_data`; `usbatm_usb_probe()`, `usbatm_usb_disconnect()`, `to_usbatm_driver_data()`.
- Dependencies/integration: ties modem-specific drivers to the `usbatm.c` core via lifecycle callbacks and endpoint/padding parameters; also provides logging helpers that bridge USB and ATM contexts.
- Risks/study notes: comments define the expected callback order (`bind`, `heavy_init`, `atm_start`, …, `atm_stop`, `unbind`); `to_usbatm_driver_data()` reflects a deliberate lifetime convention where `driver_data` is cleared after unbind.
