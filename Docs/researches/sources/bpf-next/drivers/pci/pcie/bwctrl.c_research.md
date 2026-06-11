# Research: sources/bpf-next/drivers/pci/pcie/bwctrl.c

Source group: `group-002961-cdb622a6eb5f`
Grouped report: `Docs/researches/groups/group-002961-cdb622a6eb5f_research.md`

## `sources/bpf-next/drivers/pci/pcie/bwctrl.c`
- PCIe bandwidth controller service: handles Link Bandwidth Management/Autonomous Bandwidth interrupts, refreshes cached link speed, and provides controlled Target Link Speed changes for ports.
- Key symbols: `struct pcie_bwctrl_data` contains a per-port speed-change mutex and optional thermal cooling device; `pcie_set_target_speed()` is the public speed-change entry; `pcie_bwnotif_probe()/irq()/remove()` implement the service driver.
- Dependencies/integration: hooked into port service `PCIE_PORT_SERVICE_BWCTRL`; uses `pcie_update_link_speed()`, `pcie_retrain_link()`, `supported_speeds`, and a global RW semaphore to prevent teardown during speed changes.
- Risk/study notes: requested speed is filtered through both port and first downstream device capabilities, so callers may receive `-EAGAIN` even after a successful retrain if the exact requested speed was not achieved.
