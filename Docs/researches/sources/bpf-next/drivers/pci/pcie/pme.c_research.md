# Research: sources/bpf-next/drivers/pci/pcie/pme.c

Source group: `group-002961-cdb622a6eb5f`
Grouped report: `Docs/researches/groups/group-002961-cdb622a6eb5f_research.md`

## `sources/bpf-next/drivers/pci/pcie/pme.c`
- Native PCIe PME service for Root Ports/RCECs. It enables Root PME interrupts, resolves the Requester ID back to the originating device or subordinate PCI bridge, and triggers wake/resume handling.
- Key symbols: boot param `pcie_pme=nomsi` flips `pcie_pme_msi_disabled`; per-service state lives in `struct pcie_pme_service_data`; main execution path is `pcie_pme_irq()` -> scheduled `pcie_pme_work_fn()` -> `pcie_pme_handle_request()`.
- Dependencies/integration: registered as `PCIE_PORT_SERVICE_PME` by the port bus, shares vectors with hotplug/BWCTRL when MSI/MSI-X is used, and relies on `pci_check_pme_status()`, `pm_request_resume()`, and RCEC walks for wake-capable marking.
- Risk/study notes: Requester ID decoding is messy for non-PCIe devices behind PCIe-to-PCI bridges, so the code has several fallback scans and may log “Spurious native interrupt!” when it cannot validate the source.
