# Research: sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-reg.h

Source group: `group-002663-b67ef3af96f5`
Grouped report: `Docs/researches/groups/group-002663-b67ef3af96f5_research.md`

## `sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac-reg.h`
Exhaustive register/bitfield definition header for XLGMAC MAC, MMC, MTL, DMA, and descriptor formats, plus helper address macros like `XLGMAC_MTL_REG` and `XLGMAC_DMA_REG`. This is the binary interface the Synopsys driver programs against; study it with `dwc-xlgmac-hw.c`, and note placeholder/opaque names like `DMA_SBMR_UNDEF_*` where the code is relying on undocumented or underspecified hardware bits.
