# Research: sources/bpf-next/drivers/usb/dwc3/dwc3-haps.c

Source group: `group-003410-cf2dcc4ea692`
Grouped report: `Docs/researches/groups/group-003410-cf2dcc4ea692_research.md`

## `sources/bpf-next/drivers/usb/dwc3/dwc3-haps.c`
- Purpose: PCI glue for Synopsys HAPS platforms that instantiates the DWC3 platform device from PCI resources and attaches a software node with core properties.
- Important symbols/config: `struct dwc3_haps`, `dwc3_haps_probe/remove`, `initial_properties`/`dwc3_haps_swnode`, PCI ID table with one entry constrained by USB class to avoid false matches.
- Dependencies: PCI core, platform device APIs, software node/property framework.
- Integration role: converts a PCI-discovered block into the standard platform-style DWC3 core instance expected by the rest of the driver stack.
- Risks: resource translation is simple but relies on PCI BAR0 and IRQ naming conventions; software-node properties are static and may not cover future platform quirks; incorrect class matching would bind this to non-USB Synopsys devices, hence the explicit class workaround.
- Study notes: this is a clean example of using software properties to steer `core.c` without DT/ACPI firmware bindings.
