# Research: sources/bpf-next/arch/powerpc/kernel/pci_dn.c

Source group: `group-000822-18a65d8d54d8`
Grouped report: `Docs/researches/groups/group-000822-18a65d8d54d8_research.md`

## `sources/bpf-next/arch/powerpc/kernel/pci_dn.c`
- Purpose: manages `pci_dn` firmware metadata objects associated with PCI OF nodes, including VF synthetic nodes and EEH attachment.
- Important symbols/config: lookup helpers `pci_get_pdn()` / `pci_get_pdn_by_devfn()`, creation/destruction `pci_add_device_node_info()` / `pci_remove_device_node_info()`, VF helpers `add_sriov_vf_pdns()` / `remove_sriov_vf_pdns()`, subtree init `pci_devs_phb_init_dynamic()`.
- Dependencies: OF node hierarchy, `struct pci_controller`, optional `CONFIG_EEH` and `CONFIG_PCI_IOV`, PCI fixup hook `pci_dev_pdn_setup`.
- Integration role: gives PCI devices fast access to firmware-side topology/class/vendor data and maintains synthetic entries when the PCI core creates devices that lack OF nodes, especially SR-IOV VFs.
- Risks: lifetime is subtle: `pci_dn` removal may be deferred until `pci_dev` release; VF lists are hung off parent bridge metadata and must stay synchronized with PCI core SR-IOV state.
- Study notes: separate fast-path lookup from slow hierarchy walk. The file is primarily about identity/lifetime, not configuration space access.
