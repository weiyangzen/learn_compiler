# Research: sources/bpf-next/include/trace/events/pci.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/pci.h`
Purpose: traces generic PCI hotplug and PCIe link events. Important symbols/configuration: `PCI_HOTPLUG_EVENT` is exported to userspace with `TRACE_DEFINE_ENUM`, then reused for symbolic printing; `pci_hp_event` intentionally takes resolved strings (`port_name`, `slot`) instead of driver-specific controller structs; `pcie_link_event` records type, reason, current/max bus speed, width, flit mode, and filtered `LNKSTA` flags. Dependencies: `uapi/linux/pci_regs.h`, `linux/tracepoint.h`, and PCI core helpers like `pci_name()`/`pci_pcie_type()`. Integration role: stable cross-driver hotplug/link trace ABI. Risks/study notes: enum/value stability matters to userspace parsers, and some semantics remain numeric (`reason`, `type`) rather than symbolic here.
