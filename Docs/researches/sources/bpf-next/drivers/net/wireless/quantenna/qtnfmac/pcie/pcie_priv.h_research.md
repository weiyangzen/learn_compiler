# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/pcie/pcie_priv.h

Source group: `group-002848-501025ab324e`
Grouped report: `Docs/researches/groups/group-002848-501025ab324e_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/pcie/pcie_priv.h`
This header defines the shared PCIe private state `qtnf_pcie_bus_priv`, common constants, backend callback slots, and helpers like `qtnf_non_posted_write()`. The critical fields are descriptor-ring sizes and indices, TX/RX SKB arrays, SHM IPC endpoints, workqueue/tasklet hooks, DMA BAR pointers, and diagnostic counters. Integration-wise it is the common contract between `pcie.c` and the Pearl/Topaz implementations; risk is mostly lock-discipline and ordering correctness around MMIO, DMA rings, and reclaim paths.
