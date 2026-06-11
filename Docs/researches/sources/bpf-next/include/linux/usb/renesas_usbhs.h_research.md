# Research: sources/bpf-next/include/linux/usb/renesas_usbhs.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/renesas_usbhs.h`
- Purpose: platform integration contract for the Renesas USBHS driver family, covering callbacks, pipe layout, DMA channels, and controller capabilities.
- Important symbols: module-role enum (`USBHS_HOST`/`USBHS_GADGET`), `struct renesas_usbhs_platform_callback`, `struct renesas_usbhs_driver_pipe_config`, `struct renesas_usbhs_driver_param`, `struct renesas_usbhs_platform_info`, and `RENESAS_USBHS_PIPE()`.
- Dependencies/integration: platform code fills callback hooks for power, PHY reset, ID/VBUS sensing, and extcon notifications; driver code consumes pipe config, DMA IDs, and feature flags.
- Risks/study notes: several fields are optional and chip-specific; pipe configuration and FIFO sizing are central to correct endpoint behavior, while DMA channel direction comments imply hard requirements not enforced by types.
