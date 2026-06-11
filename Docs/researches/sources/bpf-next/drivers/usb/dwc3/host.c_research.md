# Research: sources/bpf-next/drivers/usb/dwc3/host.c

Source group: `group-003412-80c6ed1359e2`
Grouped report: `Docs/researches/groups/group-003412-80c6ed1359e2_research.md`

## `sources/bpf-next/drivers/usb/dwc3/host.c`
- Purpose: host-side DWC3 glue that instantiates an `xhci-hcd` platform device over the DWC3 xHCI resources.
- Important symbols/configuration: `dwc3_power_off_all_roothub_ports()`, `dwc3_host_get_irq()`, `dwc3_host_init()`, `dwc3_host_exit()`, and `dwc3_xhci_plat_quirk`. It adds software-node properties like `usb3-lpm-capable`, `usb2-lpm-disable`, `quirk-broken-port-ped`, and `num-hc-interrupters`.
- Dependencies: xHCI core/platform headers, OF/IRQ/platform-device APIs, DWC3 core state in `struct dwc3`.
- Integration role: selected by DWC3 core/glue when controller enters host mode; it translates DWC3 resources and quirks into a child xHCI device instance.
- Risks: temporary ioremap of xHCI regs for early port power-off is low-level and assumes correct resource windows. IRQ selection has fallback paths that depend on platform naming conventions. Software-node quirks materially affect child-host behavior.
- Study notes: this file is thin by design; most real host logic lives in xHCI. The interesting part is how DWC3 platform quirks are forwarded into xHCI properties.
