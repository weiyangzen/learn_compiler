# Research: sources/bpf-next/drivers/pci/pcie/dpc.c

Source group: `group-002961-cdb622a6eb5f`
Grouped report: `Docs/researches/groups/group-002961-cdb622a6eb5f_research.md`

## `sources/bpf-next/drivers/pci/pcie/dpc.c`
- Downstream Port Containment service driver. It enables DPC, handles DPC interrupts in a threaded path, logs containment causes including RP PIO logs, coordinates with hotplug/EDR, and resets the link for recovery.
- Key symbols: `dpc_reset_link()` is the reset callback used by recovery; `dpc_process_error()` decodes trigger reasons; `pci_dpc_recovered()` exposes hotplug synchronization; `pci_dpc_init()` caches RP extension/log sizing.
- Dependencies: requires native AER or explicit `pcie_ports_dpc_native`; interacts with AER helpers (`aer_print_error()`, `pci_aer_raw_clear_status()`), recovery core (`pcie_do_recovery()`), and TLP log utilities.
- Risk/study notes: special handling for surprise removal avoids treating async hot-unplug side effects as recoverable DPC faults. Timeouts around `RP_BUSY`, link inactive waits, and secondary-bus bringup are central failure points.
