# Research: sources/bpf-next/drivers/pci/endpoint/pci-ep-cfs.c

Source group: `group-002954-05bff8eb8c7e`
Grouped report: `Docs/researches/groups/group-002954-05bff8eb8c7e_research.md`

## `sources/bpf-next/drivers/pci/endpoint/pci-ep-cfs.c`
- Purpose: configfs control plane for the PCI endpoint subsystem, creating controller groups, function groups, per-function primary/secondary link points, and generic EPF header/interrupt attributes.
- Important symbols/config: `struct pci_epf_group` wraps an EPF instance plus `primary`/`secondary` subgroups; `struct pci_epc_group` tracks an EPC and its `start` state; configfs attributes cover header fields (`vendorid`, `deviceid`, class codes, etc.) and interrupt counts (`msi_interrupts`, `msix_interrupts`).
- Dependencies/integration: links configfs items to runtime objects via `pci_epc_add_epf()/remove_epf()`, `pci_epf_bind()/unbind()`, and `pci_epc_notify_pending_init()`; function-type-specific subgroups are added through the EPF driver’s `add_cfs()` callback.
- Risks/study notes: link/unlink operations call `pci_epf_bind()` on each interface attach, so multi-interface EPFs must tolerate partial binding until both sides are present; `drop_link` warns if an EPC is started, making lifecycle ordering important; object naming is IDR-backed (`<function-name>.<index>`), so external scripts should not assume stable instance numbers across recreation.
