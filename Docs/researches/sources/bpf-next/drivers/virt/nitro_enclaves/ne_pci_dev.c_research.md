# Research: sources/bpf-next/drivers/virt/nitro_enclaves/ne_pci_dev.c

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/nitro_enclaves/ne_pci_dev.c`
- Purpose: Nitro Enclaves PCI transport driver. It owns MMIO command submission/reply retrieval, MSI-X setup, out-of-band event delivery, and registration of the miscdevice once the PCI device is ready.
- Important symbols: `ne_do_request()`, `ne_submit_request()`, `ne_wait_for_reply()`, `ne_reply_handler()`, `ne_event_handler()`, `ne_event_work_handler()`, `ne_setup_msix()/ne_teardown_msix()`, `ne_pci_dev_enable/disable()`, `ne_pci_probe/remove/shutdown()`.
- Dependencies/integration: uses PCI BAR MMIO protocol from `ne_pci_dev.h`, global `ne_devs`, reply waitqueue plus `cmd_reply_avail`, and workqueue-based scanning of enclave states.
- Risks: all commands are serialized on one mutex and one reply flag, so concurrency is intentionally collapsed; event work queries every running enclave on each event; shutdown and remove paths duplicate substantial teardown logic; interrupt-driven reply protocol assumes one outstanding request at a time.
- Study notes: this is effectively the device RPC layer for the higher-level miscdevice logic.
