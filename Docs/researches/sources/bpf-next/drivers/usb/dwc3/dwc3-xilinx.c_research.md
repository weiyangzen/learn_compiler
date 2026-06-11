# Research: sources/bpf-next/drivers/usb/dwc3/dwc3-xilinx.c

Source group: `group-003411-cff54a8bc72e`
Grouped report: `Docs/researches/groups/group-003411-cff54a8bc72e_research.md`

## `sources/bpf-next/drivers/usb/dwc3/dwc3-xilinx.c`
- Purpose: Xilinx ZynqMP/Versal glue that handles reset sequencing, optional USB3 PHY, DMA coherency routing, software-node injection, child population, and PM.
- Key symbols/config: `struct dwc3_xlnx`; platform init function pointer selected from OF match; ZynqMP path controls `usb_crst`/`usb_hibrst`/`usb_apbrst`, PIPE clock select, power-present, optional ULPI reset GPIO; `dwc3_set_swnode()` injects `snps,gsbuscfg0-reqinfo=0xffff` for coherent DMA children.
- Dependencies/integration: depends on bulk clocks, optional PHY, reset controls, `of_dma_is_coherent()`/`device_iommu_mapped()`, managed software nodes, and `of_platform_populate()` for the DWC3 child.
- Risks/study notes: ZynqMP reset behavior intentionally differs when `usb3-phy` is absent to avoid breaking existing configurations; PM suspend/resume only explicitly tears down/restarts the PHY and clocks, so wrapper register persistence assumptions should be validated on each platform.
