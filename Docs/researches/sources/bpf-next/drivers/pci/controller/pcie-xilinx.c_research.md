# Research: sources/bpf-next/drivers/pci/controller/pcie-xilinx.c

Source group: `group-002953-ff6269915880`
Grouped report: `Docs/researches/groups/group-002953-ff6269915880_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-xilinx.c`
- Purpose: older Xilinx AXI PCIe host controller driver with single-register-window ECAM/config access and a monolithic top-level interrupt handler.
- Important symbols: `struct xilinx_pcie` stores register base plus MSI and legacy IRQ domains; `xilinx_pcie_intr_handler()` decodes all controller interrupts, including a FIFO-based INTx/MSI path through `RPIFR1/2`.
- MSI design: supports 128 MSI vectors using a bitmap (`msi_map`); `xilinx_compose_msi_msg()` targets an aligned physical page derived from `virt_to_phys(pcie)`, and `xilinx_init_dev_msi_info()` overrides `irq_ack` because top-level ACK is done in the main ISR.
- Dependencies/integration: DT-only driver, using `of_address_to_resource()` for the controller window and `irq_of_parse_and_map()` for the single shared IRQ. ECAM is mapped from the same `reg_base`.
- Risks: MSI target address is synthesized from the in-memory `struct xilinx_pcie`, which is subtle and hardware-specific; interrupt handling mixes logging, error clearing, INTx/MSI demux, and final IDR ACK in one path, so any ordering bug affects all interrupt classes.
- Study notes: useful baseline for understanding later Xilinx drivers; many register names and event classes carry forward into `pcie-xilinx-dma-pl.c`.
