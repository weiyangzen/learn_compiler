# Research: sources/bpf-next/drivers/pci/hotplug/cpci_hotplug.h

Source group: `group-002955-9f6c1f573320`
Grouped report: `Docs/researches/groups/group-002955-9f6c1f573320_research.md`

## `sources/bpf-next/drivers/pci/hotplug/cpci_hotplug.h`
- Purpose: shared ABI/header for CompactPCI hotplug core and board/controller drivers.
- Important symbols: PICMG 2.1 hot-swap CSR bit definitions (`HS_CSR_*`); core `struct slot`; controller registration interface `struct cpci_hp_controller` and `struct cpci_hp_controller_ops`; exported lifecycle APIs `cpci_hp_register_*`, `cpci_hp_start/stop`.
- Integration role: defines the contract between platform-specific controller drivers (`cpcihp_generic`, `cpcihp_zt5550`) and the shared CompactPCI core.
- Dependencies: Linux PCI and `pci_hotplug` core.
- Risks: `struct slot` stores live `pci_dev *` and hotplug state bits with little encapsulation, so users of this header must obey core locking expectations from implementation files.
- Study notes: treat this as the public internal interface; the most important runtime invariants are the slot/controller callbacks and the meaning of `adapter_status`, `latch_status`, and `extracting`.
