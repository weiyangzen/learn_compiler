# Research: sources/bpf-next/drivers/pci/controller/pcie-iproc-platform.c

Source group: `group-002951-0b7a8992c75e`
Grouped report: `Docs/researches/groups/group-002951-0b7a8992c75e_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-iproc-platform.c`
- Purpose: platform-device front-end for the shared iProc PCIe core.
- Important symbols: OF match table maps compatibles to `enum iproc_pcie_type`; `iproc_pltfm_pcie_probe()` fills a shared `struct iproc_pcie` from platform resources and DT properties before handing off to the common core.
- Configuration: `brcm,pcie-ob` plus `brcm,pcie-ob-axi-offset` enables software outbound-window programming; presence of `dma-ranges` enables inbound mapping. Optional PHY is fetched as `"pcie-phy"`.
- Integration: PAXC/PAXC_V2 suppress legacy INTx mapping by clearing `map_irq`; everything else is delegated to `iproc_pcie_setup()`. Remove/shutdown call the shared helpers.
- Risks/study notes: the match `.data` values are enum constants cast through pointer/integer conversions. When outbound mapping is requested, missing `brcm,pcie-ob-axi-offset` is fatal very early.
