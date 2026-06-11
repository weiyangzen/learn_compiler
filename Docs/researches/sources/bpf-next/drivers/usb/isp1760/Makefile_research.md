# Research: sources/bpf-next/drivers/usb/isp1760/Makefile

Source group: `group-003442-040caffcd925`
Grouped report: `Docs/researches/groups/group-003442-040caffcd925_research.md`

## `sources/bpf-next/drivers/usb/isp1760/Makefile`
Purpose: build composition for the ISP1760 driver family.

Important symbols/configuration:
- Base object set: `isp1760-core.o isp1760-if.o`.
- Optional objects:
  - `isp1760-hcd.o` when `CONFIG_USB_ISP1760_HCD`
  - `isp1760-udc.o` when `CONFIG_USB_ISP1761_UDC`
- Final module/object: `obj-$(CONFIG_USB_ISP1760) += isp1760.o`.

Dependencies/integration:
- Mirrors the Kconfig role-selection booleans.

Risks:
- None in logic; the key point is that host/device support is link-time selectable under one top-level driver.

Study notes:
- `isp1760-if.o` is always present; it is the bus glue that calls into core registration.
