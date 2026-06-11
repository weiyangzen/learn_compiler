# Research: sources/bpf-next/include/linux/pci-tsm.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/pci-tsm.h`
Purpose: framework for PCI TEE Security Manager integration, covering secure link establishment, TDISP guest requests, and device security state transitions. Important symbols are `struct pci_tsm_ops` with mutually exclusive `link_ops` vs `devsec_ops`, core state holders `struct pci_tsm`, `struct pci_tsm_pf0`, `struct pci_tdi`, `is_pci_tsm_pf0()`, `enum pci_tsm_req_scope`, and registration/bind/guest-request helpers. Dependencies include mutexes, PCI/DOE, KVM, TSM device abstraction, and `sockptr_t`; integration role is security-sensitive glue between platform TSMs, device security managers, confidential VMs, and PCIe IDE/SPDM/TDISP flows. Risks/study notes: concurrency/locking contracts are explicitly documented and central, request scope is part of the kernel security model, and config-disabled stubs often fail with `-ENXIO`, so callers must treat this as optional infrastructure rather than always-present PCI capability.
