# Research: sources/bpf-next/drivers/usb/isp1760/Kconfig

Source group: `group-003442-040caffcd925`
Grouped report: `Docs/researches/groups/group-003442-040caffcd925_research.md`

## `sources/bpf-next/drivers/usb/isp1760/Kconfig`
Purpose: Kconfig entry for the NXP ISP1760/1761/1763 USB controller family, including host-only, gadget-only, and dual-role build modes.

Important symbols/configuration:
- Top-level `CONFIG_USB_ISP1760` is a tristate and selects `REGMAP_MMIO`.
- Internal booleans `USB_ISP1760_HCD` and `USB_ISP1761_UDC` are selected by the role choice.
- Choice entries:
  - `USB_ISP1760_HOST_ROLE`
  - `USB_ISP1760_GADGET_ROLE`
  - `USB_ISP1760_DUAL_ROLE`
- Dependency expressions ensure host mode tracks `USB` and gadget mode tracks `USB_GADGET`.

Dependencies/integration:
- Controls whether `isp1760-hcd.o` and/or `isp1760-udc.o` are linked from the local `Makefile`.
- Dual-role support is build-time composition, not OTG runtime support.

Risks:
- Help text explicitly says no isochronous or OTG support.
- The dependency expressions tie module/built-in combinations tightly; mismatched subsystem states will disable options.

Study notes:
- Read this with the `Makefile`: Kconfig decides which subdrivers become part of `isp1760.o`.
