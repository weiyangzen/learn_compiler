# Research: sources/bpf-next/drivers/pci/endpoint/pci-epf-core.c

Source group: `group-002954-05bff8eb8c7e`
Grouped report: `Docs/researches/groups/group-002954-05bff8eb8c7e_research.md`

## `sources/bpf-next/drivers/pci/endpoint/pci-epf-core.c`
- Purpose: core EPF bus/library implementing EPF device creation, driver registration, PF/VF association, bind/unbind orchestration, configfs exposure, and BAR memory allocation helpers.
- Important symbols/config: `pci_epf_bind()/unbind()`, `pci_epf_add_vepf()/remove_vepf()`, `pci_epf_alloc_space()`, `pci_epf_assign_bar_space()`, `pci_epf_align_inbound_addr()`, and bus-level pieces `pci_epf_bus_type`, `pci_epf_create()`, `__pci_epf_register_driver()`.
- Dependencies/integration: coordinates EPF drivers with EPC controllers from `pci-epc-core.c`; configfs function groups are auto-created per `pci_epf_device_id`; BAR allocation uses coherent DMA on the EPC parent device and populates `epf->bar[]` or `epf->sec_epc_bar[]`.
- Risks/study notes: PF bind walks and binds all attached VFs first, then the PF, and the shared error path falls back to `pci_epf_unbind()`, so partial VF initialization needs careful review in function drivers; `pci_epf_align_inbound_addr()` assumes BAR-size alignment rather than consulting controller-specific alignment constraints, which is fine for many controllers but not a universal hardware truth.
