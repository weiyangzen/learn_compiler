# Research: sources/bpf-next/drivers/pci/hotplug/acpiphp.h

Source group: `group-002954-05bff8eb8c7e`
Grouped report: `Docs/researches/groups/group-002954-05bff8eb8c7e_research.md`

## `sources/bpf-next/drivers/pci/hotplug/acpiphp.h`
- Purpose: shared internal definitions for the ACPI PCI hotplug driver family.
- Important symbols/config: core structs are `slot`, `acpiphp_bridge`, `acpiphp_slot`, `acpiphp_func`, `acpiphp_context`, and `acpiphp_attention_info`; flags include `SLOT_ENABLED`, `SLOT_IS_GOING_AWAY`, `FUNC_HAS_STA`, `FUNC_HAS_EJ0`.
- Dependencies/integration: ties ACPI namespace objects to PCI hotplug core objects (`struct hotplug_slot`, `struct pci_bus`, `struct pci_dev`) and declares the attention hook registration API used by platform extensions.
- Risks/study notes: slot/function identity and lifetime are spread across linked lists plus ACPI hotplug contexts, so most bugs in this subsystem are likely ownership/refcount/state-sync bugs rather than pure algorithmic issues.
