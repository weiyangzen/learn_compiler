# Research: sources/bpf-next/drivers/pci/pcie/err.c

Source group: `group-002961-cdb622a6eb5f`
Grouped report: `Docs/researches/groups/group-002961-cdb622a6eb5f_research.md`

## `sources/bpf-next/drivers/pci/pcie/err.c`
- Shared PCIe error recovery core used by AER/DPC/EDR. It broadcasts `pci_error_handlers` callbacks across the affected subtree, manages runtime-PM references, handles state transitions, requests resets when needed, and finishes with resume or permanent failure.
- Key symbols: `merge_result()` combines driver votes; `report_error_detected()/mmio_enabled()/slot_reset()/resume()` wrap callback sequencing; `pcie_do_recovery()` is the public orchestrator.
- Dependencies/integration: walks either a bridge subtree or a single RCEC/RCiEP via `pci_walk_bridge()`, calls platform/port reset callback supplied by the caller, and clears AER state only when native ownership exists.
- Risk/study notes: one non-bridge child lacking `error_detected` forces `PCI_ERS_RESULT_NO_AER_DRIVER`, which suppresses further recovery callbacks for the subtree. Study the bridge-selection rules carefully because recovery scope depends on where the error was detected.
