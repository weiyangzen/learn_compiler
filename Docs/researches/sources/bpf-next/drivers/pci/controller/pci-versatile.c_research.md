# Research: sources/bpf-next/drivers/pci/controller/pci-versatile.c

Source group: `group-002950-68bdbbe347b6`
Grouped report: `Docs/researches/groups/group-002950-68bdbbe347b6_research.md`

## `sources/bpf-next/drivers/pci/controller/pci-versatile.c`
Minimal ARM Versatile FPGA PCI host driver. It maps config windows, identifies the onboard PCI core by scanning slots, self-configures that core, and then exposes standard PCI enumeration.

Important symbols/configuration: global `versatile_pci_base`/`versatile_cfg_base[]` back simple config access in `versatile_map_bus()`. Boot-time parameter `pci_slot_ignore=` populates `pci_slot_ignore`; probe also sets it for the discovered FPGA core slot. `versatile_pci_probe()` programs inbound/outbound memory maps, enables master/memory/invalidate on the local core, sets BARs to SDRAM base, writes `PCI_SELFID`, and uses a sentinel `PCI_INTERRUPT_LINE` write to tell QEMU to use correct IRQ mapping.

Dependencies/integration: uses DT platform resources, host bridge window list, generic config read/write32, and `PCI_REASSIGN_ALL_BUS`. No explicit MSI/INTx domain management is present here.

Risks: file uses global static MMIO bases, so it is effectively single-instance. It assumes the Versatile PCI core can be found by fixed ID/class scan across 32 slots. The QEMU compatibility write is subtle and easy to miss if debugging interrupt behavior.

Study notes: this is mostly board glue. The most interesting parts are the self-discovery of the local FPGA PCI core and the slot-ignore mechanism for both user-specified and self-owned devices.
