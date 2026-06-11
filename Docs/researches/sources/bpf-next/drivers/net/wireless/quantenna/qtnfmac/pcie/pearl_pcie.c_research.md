# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/pcie/pearl_pcie.c

Source group: `group-002848-501025ab324e`
Grouped report: `Docs/researches/groups/group-002848-501025ab324e_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/pcie/pearl_pcie.c`
This is the Pearl-specific PCIe transport and firmware-loader implementation. It defines the endpoint ABI structs (`qtnf_pearl_bda`, TX/RX BDs, FW header), manages HDP/HHBM registers, builds DMA rings, handles IRQ masking, NAPI RX, tasklet TX reclaim, optional metadata-tagged TX, and firmware upload via block packets plus explicit RC/EP sync bits. It depends on `pcie_priv.h`, `pearl_pcie_regs.h`, `pearl_pcie_ipc.h`, SHM IPC, and core attach; main risks are MMIO state-machine fragility, DMA/ring index correctness, timeout/retry logic during firmware upload, and concurrency across spinlocks, tasklet, NAPI, and workqueue. Study `qtnf_pcie_pearl_probe()`, `qtnf_pcie_skb_send()`, `qtnf_pcie_pearl_rx_poll()`, and `qtnf_pearl_fw_work_handler()` together.
