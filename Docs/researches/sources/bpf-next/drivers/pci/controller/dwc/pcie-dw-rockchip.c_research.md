# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-dw-rockchip.c

Source group: `group-002947-0831458157d8`
Grouped report: `Docs/researches/groups/group-002947-0831458157d8_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-dw-rockchip.c`
Rockchip-specific glue for DWC in both RC and EP modes, adding APB-side control, LTSSM handling, INTx domain support, optional LTSSM tracing, L1SS/L0s policy, SoC feature tables, and endpoint quirks. Important pieces are APB register definitions, `rockchip_pcie_host_init()`, `rockchip_pcie_ep_sys_irq_thread()`, `rockchip_pcie_get_ltssm()`, EP feature descriptors for RK3568/RK3588, and the RK3588 ATS hiding quirk. Integration role is a substantial silicon adapter on top of the generic DWC code; risks include APB-side interrupt semantics, SoC-specific reserved BAR exposure on RK3588, conditional L1SS advertisement via `supports-clkreq`, and debug FIFO trace logic that only exists under tracing.
