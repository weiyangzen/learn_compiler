# Research: sources/bpf-next/drivers/pci/endpoint/pci-ep-msi.c

Source group: `group-002954-05bff8eb8c7e`
Grouped report: `Docs/researches/groups/group-002954-05bff8eb8c7e_research.md`

## `sources/bpf-next/drivers/pci/endpoint/pci-ep-msi.c`
- Purpose: helper library for allocating MSI-backed “doorbell” interrupts for EPFs and capturing the resulting MSI messages for later use by endpoint-side code.
- Important symbols/config: `pci_epf_alloc_doorbell()`, `pci_epf_free_doorbell()`, and internal callback `pci_epf_write_msi_msg()`; state is stored in `epf->db_msg[]` with `virq` and captured `struct msi_msg`.
- Dependencies/integration: requires an immutable parent MSI domain from the EPC parent device, uses `platform_device_msi_init_and_alloc_irqs()`, and writes messages back into the first EPF attached to the EPC.
- Risks/study notes: explicitly does not support multiple EPFs on one EPC (`TODO: Multi-EPF support` plus first-entry lookup); `pci_epf_write_msi_msg()` resolves the EPC by device name on each callback and silently returns if lookup fails, so failures may surface as missing doorbell metadata rather than a hard error.
