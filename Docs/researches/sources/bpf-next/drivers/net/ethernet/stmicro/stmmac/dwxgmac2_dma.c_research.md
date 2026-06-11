# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwxgmac2_dma.c

Source group: `group-002655-c16116659d24`
Grouped report: `Docs/researches/groups/group-002655-c16116659d24_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwxgmac2_dma.c`
Purpose: XGMAC DMA/MTL implementation of `struct stmmac_dma_ops`, covering reset, AXI/sysbus setup, per-channel init, FIFO thresholds, interrupt handling, hardware feature discovery, queue mode, SPH, TSO, TBS, ring length/tail programming, and channel start/stop. Key outputs are `dwxgmac210_dma_ops` and the `dwxgmac2_get_hw_feature()` parser that translates `XGMAC_HW_FEATURE*` registers into `dma_features`. It depends on `stmmac.h` and `dwxgmac2.h` and supplies the DMA half of the hardware interface selected in `hwif.c` and consumed by queue/ring code and ethtool dumps. Risks/study notes: feature decoding has hardware-version-specific assumptions (`mbps_10_100` only inferred for newer cores), interrupt clearing masks only enabled bits, and mode programming mixes MTL and MAC flow-control state so queue reconfiguration order matters.
