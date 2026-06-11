# Research: sources/bpf-next/drivers/pci/hotplug/cpqphp.h

Source group: `group-002955-9f6c1f573320`
Grouped report: `Docs/researches/groups/group-002955-9f6c1f573320_research.md`

## `sources/bpf-next/drivers/pci/hotplug/cpqphp.h`
- Purpose: primary internal header for the Compaq/Intel PCI hotplug driver, defining firmware data layouts, controller/slot/resource structures, constants, and many inline MMIO helpers.
- Important symbols: SMBIOS/ROM/HRT structs; runtime structs `pci_func`, `slot`, `pci_resource`, `controller`, `resource_lists`; controller event codes and slot state enums; inline LED/power/speed helpers; exported cross-file function prototypes.
- ABI-relevant details: packed layouts for SMBIOS, hotplug resource table, and controller registers; direct register-offset enums used for MMIO programming.
- Integration role: central shared contract across `cpqphp_core.c`, `cpqphp_ctrl.c`, and `cpqphp_nvram.c`.
- Risks: many packed firmware/hardware structs and bitfield interpretations; large global surface (`cpqhp_ctrl_list`, `cpqhp_slot_list`, routing table, IRQ defaults) increases coupling.
- Study notes: understanding `struct controller`, `struct pci_func`, and the inline LED/power/status helpers is prerequisite for the rest of the cpqphp code.
