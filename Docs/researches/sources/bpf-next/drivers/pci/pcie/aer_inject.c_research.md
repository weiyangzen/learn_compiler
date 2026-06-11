# Research: sources/bpf-next/drivers/pci/pcie/aer_inject.c

Source group: `group-002961-cdb622a6eb5f`
Grouped report: `Docs/researches/groups/group-002961-cdb622a6eb5f_research.md`

## `sources/bpf-next/drivers/pci/pcie/aer_inject.c`
- Software AER injector for testing error paths without hardware faults. It intercepts PCI config reads/writes by swapping `pci_bus->ops`, simulates AER capability registers, and forces an interrupt into the live AER service.
- Key symbols: userspace ABI is `struct aer_error_inj` written to miscdevice `aer_inject`; in-kernel state is tracked in `struct aer_error` and `einjected`; `aer_inject()` populates endpoint and Root Port/RCEC error state and calls `irq_inject_interrupt()`.
- Dependencies/integration: depends on active AER service device discovery via `pcie_port_find_device(..., PCIE_PORT_SERVICE_AER)`, live `get_service_data()`, and shared `inject_lock` over both simulated errors and saved `pci_ops`.
- Risk/study notes: this code is concurrency-sensitive because it temporarily virtualizes config-space access. The `aer_mask_override` path is worth close inspection: `cor_mask &= !(einj->cor_status)` / `uncor_mask &= !(einj->uncor_status)` looks logically suspicious because it uses logical-not, not a bit mask complement.
