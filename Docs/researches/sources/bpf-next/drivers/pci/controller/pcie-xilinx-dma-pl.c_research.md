# Research: sources/bpf-next/drivers/pci/controller/pcie-xilinx-dma-pl.c

Source group: `group-002953-ff6269915880`
Grouped report: `Docs/researches/groups/group-002953-ff6269915880_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-xilinx-dma-pl.c`
- Purpose: PCIe host controller for Xilinx PL DMA bridges, supporting two register layouts via `enum xilinx_pl_dma_version` (`XDMA`, `QDMA`). The `QDMA_BRIDGE_BASE_OFF` offset and separate `cfg_base` vs `reg_base` handling are the key variant split.
- Important symbols: `struct pl_dma_pcie` is the core state; `pcie_read()/pcie_write()` abstract variant-specific register access; `xilinx_pl_dma_pcie_map_bus()` exposes ECAM; `xilinx_pl_dma_pcie_init_irq_domain()` and `xilinx_pl_dma_pcie_setup_irq()` build the INTx/event/MSI interrupt stack.
- IRQ/MSI design: one platform IRQ feeds `xilinx_pl_dma_pcie_event_flow()`, which demuxes controller events through `pldma_domain`; separate named IRQs `msi0`/`msi1` service 64 MSI vectors (`XILINX_NUM_MSI_IRQS`) via low/high status registers; INTx uses `IDRN` bits 16..19 and its own `intx_domain`.
- Dependencies/integration: depends on DT resources (`reg`, optionally `breg`, named IRQs `msi0`/`msi1`, child `interrupt-controller` node), generic ECAM helpers (`pci_ecam_create()`), and shared Xilinx interrupt numbering from `pcie-xilinx-common.h`.
- Risks: downstream config access is only guarded by a racy link-up check, explicitly noted as last-resort protection against fatal controller lockup; error paths do not always unwind all prior allocations symmetrically; MSI message address is the controller register base physical address, so resource programming must match hardware expectations.
- Study notes: compare this file with `pcie-xilinx.c` for the evolution from FIFO-based MSI/INTx handling to explicit low/high MSI registers and split event domains.
