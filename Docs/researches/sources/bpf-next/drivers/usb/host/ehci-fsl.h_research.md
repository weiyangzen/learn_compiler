# Research: sources/bpf-next/drivers/usb/host/ehci-fsl.h

Source group: `group-003431-0b76196b8105`
Grouped report: `Docs/researches/groups/group-003431-0b76196b8105_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-fsl.h`
- Purpose: register offsets and bit definitions for the Freescale non-EHCI wrapper around the EHCI core.
- Important symbols/config: offsets like `FSL_SOC_USB_CTRL`, `FSL_SOC_USB_PORTSC1`, `FSL_SOC_USB_USBMODE`, snoop/priority registers, and PHY/control bit masks such as `USB_CTRL_USB_EN`, `UTMI_PHY_EN`, `ULPI_PHY_CLK_SEL`, `PHY_CLK_VALID`.
- Dependencies/integration: included by `ehci-fsl.c`; encodes the sideband register contract that the driver uses for PHY mode selection, cache snooping, power, and PM restore.
- Risks: mixed endianness is explicit in comments; many constants are hardware-version-sensitive and used conditionally in `ehci-fsl.c`.
- Study notes: treat this header as the Freescale-specific ABI surface for the sideband MMIO block.
