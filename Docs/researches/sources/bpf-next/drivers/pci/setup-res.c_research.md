# Research: sources/bpf-next/drivers/pci/setup-res.c

Source group: `group-002964-3ab0c1be9f54`
Grouped report: `Docs/researches/groups/group-002964-3ab0c1be9f54_research.md`

## `sources/bpf-next/drivers/pci/setup-res.c`
- Purpose: low-level PCI resource claim, assignment, release, restore-to-firmware-address, BAR update, and enablement helpers.
- Important symbols:
  - `pci_std_update_resource()`: writes BAR/ROM values back to config space, including 64-bit BAR handling with temporary decode disable.
  - `pci_claim_resource()`: claims an already-programmed resource under its parent window and marks conflicts as `IORESOURCE_UNSET`.
  - `pci_revert_fw_address()`: fallback path that retries firmware’s original BAR address when fresh allocation fails.
  - `pci_align_resource()` / `pcibios_align_resource()`: alignment policy, including tighter packing for MMIO bridge windows.
  - `pci_assign_resource()` / `pci_reassign_resource()`: allocate or expand resources using bridge-window-aware matching rules.
  - `pci_release_resource()`: relinquish parent ownership and mark resource unset.
  - `pci_enable_resources()`: validates assignment/claim state before setting PCI command IO/MEM enable bits.
- Dependencies: resource tree APIs, PCI config-space access, platform hook `pcibios_retrieve_fw_addr()`, bridge-window alignment from `setup-bus.c`, and SR-IOV BAR updater for IOV resources.
- Integration role: execution layer used by bus-sizing/assignment code and by runtime resize paths to actually allocate/claim/program BARs.
- Risks:
  - `IORESOURCE_UNSET`, `IORESOURCE_PCI_FIXED`, and ROM shadow/fixed semantics are easy to mishandle.
  - 64-bit BAR updates are not atomic; the code relies on decode disable when possible to avoid transient conflicts.
  - Firmware-address fallback may succeed only on root buses or within matching bridge windows.
- Study notes: this file contains the resource-state transitions; pair it with `setup-bus.c` to understand policy vs mechanism.
