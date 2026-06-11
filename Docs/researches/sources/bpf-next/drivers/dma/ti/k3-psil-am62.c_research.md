# Research: sources/bpf-next/drivers/dma/ti/k3-psil-am62.c

Source group: `group-001273-eca4d747584c`
Grouped report: `Docs/researches/groups/group-001273-eca4d747584c_research.md`

## `sources/bpf-next/drivers/dma/ti/k3-psil-am62.c`
Provides static PSI-L endpoint maps for AM62X, split into RX/source (`am62_src_ep_map`) and TX/destination (`am62_dst_ep_map`) arrays. Important macros (`PSIL_PDMA_XY_PKT`, `PSIL_ETHERNET`, `PSIL_SAUL`, `PSIL_PDMA_MCASP`, `PSIL_CSI2RX`) compactly populate `struct psil_ep` entries with `psil_endpoint_config` flags like packet mode, EPIB need, PSD size, mapped channel, and default flow. It depends only on `k3-psil-priv.h` and the public `linux/dma/k3-psil.h` types indirectly. Integration role: data source consumed by `k3-psil.c` to resolve thread IDs for DMA clients on AM62X. Study note: the file is pure configuration; correctness is entirely in thread IDs and flow/channel metadata.
