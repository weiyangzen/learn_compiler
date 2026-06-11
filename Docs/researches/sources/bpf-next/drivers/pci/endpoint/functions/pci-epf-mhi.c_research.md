# Research: sources/bpf-next/drivers/pci/endpoint/functions/pci-epf-mhi.c

Source group: `group-002953-ff6269915880`
Grouped report: `Docs/researches/groups/group-002953-ff6269915880_research.md`

## `sources/bpf-next/drivers/pci/endpoint/functions/pci-epf-mhi.c`
- Purpose: PCI Endpoint Function driver exposing an MHI endpoint controller over PCIe, with Qualcomm-oriented device profiles and optional DMA acceleration.
- Important symbols: `struct pci_epf_mhi` owns EPF state, MMIO BAR mapping, MHI controller object, DMA channels, and async completion workqueue; `pci_epf_mhi_ep_info` tables (`sdx55_info`, `sm8450_info`, `sa8775p_info`) define per-platform headers, BAR choice, MSI count, MRU, and DMA usage.
- Data path: non-DMA mode uses temporary endpoint address mappings (`pci_epc_mem_alloc_addr()` + `pci_epc_map_addr()`) to copy host buffers via iATU-style access; DMA-capable variants switch `mhi_ep_cntrl` read/write ops to eDMA-backed sync/async functions for larger transfers.
- Dependencies/integration: sits on top of the endpoint framework (`pci_epf`, `pci_epc`), MHI endpoint core (`mhi_ep_register_controller()`), DMAEngine, platform resources `mmio` and IRQ `doorbell`, and per-EPC alignment constraints from `pci_epc_get_features()`.
- Risks: DMA resources are deinitialized in multiple lifecycle paths (`link_down`, `epc_deinit`, `unbind`, error exits), so ordering mistakes could double-release or leave stale pointers if control flow changes; async DMA completions depend on the callback and workqueue path to invoke `buf_info->cb`, so teardown while transfers are in flight would be delicate.
- Study notes: follow lifecycle callbacks in `pci_epf_mhi_event_ops`: `epc_init` prepares BAR/MSI/header, `link_up` registers MHI controller, `bus_master_enable` powers it up, and `link_down`/`unbind` tear it down. The `vector + 1` MSI conversion is an important API mismatch workaround.
