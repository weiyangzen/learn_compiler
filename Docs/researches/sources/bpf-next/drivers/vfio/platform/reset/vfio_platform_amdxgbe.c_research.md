# Research: sources/bpf-next/drivers/vfio/platform/reset/vfio_platform_amdxgbe.c

Source group: `group-003472-2bf297310e13`
Grouped report: `Docs/researches/groups/group-003472-2bf297310e13_research.md`

## `sources/bpf-next/drivers/vfio/platform/reset/vfio_platform_amdxgbe.c`
Purpose: deprecated reset handler for AMD XGBE VFIO platform devices, reusing native-driver style MDIO/MAC reset sequencing. Key symbols are `xmdio_read()`, `xmdio_write()`, and `vfio_platform_amdxgbe_reset()`, which map two register regions, reset PHY via MDIO, disable AN/AN IRQs, and perform MAC software reset through `DMA_MR`. Integration is via `module_vfio_reset_handler("amd,xgbe-seattle-v1a", ...)`, so common VFIO platform code can discover it by device `compatible`. Risks/study notes: it assumes `regions[0]` and `regions[1]` are XGMAC/XPCS in that order, leaves mappings cached in `reg->ioaddr`, and timeouts only warn rather than fail.
