# Research: sources/bpf-next/include/trace/events/pci_controller.h

Source group: `group-003858-9da4b32a80a5`
Grouped report: `Docs/researches/groups/group-003858-9da4b32a80a5_research.md`

## `sources/bpf-next/include/trace/events/pci_controller.h`
Purpose: traces PCI controller LTSSM state transitions. Important symbols/configuration: `RATE` exports PCIe speed constants such as `PCIE_SPEED_2_5GT` through `PCI_SPEED_UNKNOWN`, and `pcie_ltssm_state_transition` stores device name, free-form state string, and rate. Dependencies: `uapi/linux/pci_regs.h` and `linux/tracepoint.h`. Integration role: controller-specific state-machine tracing with a userspace-visible rate enum vocabulary. Risks/study notes: LTSSM state itself is just a copied string, so only the rate field is structured for robust parsing.
