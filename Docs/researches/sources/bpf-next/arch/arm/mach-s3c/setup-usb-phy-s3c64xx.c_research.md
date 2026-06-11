# Research: sources/bpf-next/arch/arm/mach-s3c/setup-usb-phy-s3c64xx.c

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/setup-usb-phy-s3c64xx.c`
- Purpose: USB device-PHY bring-up/teardown for S3C64XX, including reference-clock selection from `xusbxti`, PHY power sequencing, resets, and `OTHERS.USBMASK` handling.
- Dependencies/integration: exported through `usb-phy.h`; depends on SYSCON and PHY register macros plus Linux clk API. Risks: only `USB_PHY_TYPE_DEVICE` is supported; host type returns `-EINVAL`, and clock selection silently falls back to 48 MHz.
