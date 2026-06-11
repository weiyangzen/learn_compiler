# Research: sources/bpf-next/drivers/net/ethernet/broadcom/asp2/bcmasp.h

Source group: `group-002398-15ef66195ca1`
Grouped report: `Docs/researches/groups/group-002398-15ef66195ca1_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/asp2/bcmasp.h`
- Purpose: primary shared header for the ASP 2.0 driver. It defines MMIO offsets/bitfields, descriptor formats, software state structs, IO accessor macros, packet-offload format, and cross-file APIs.
- Important symbols/configuration: `struct bcmasp_desc` is the DMA descriptor ABI; `struct bcmasp_intf` holds per-port netdev, rings, NAPI, PHY state, stats, and WOL settings; `struct bcmasp_priv` holds shared platform state, filters, clocks, IRQs, and list of interfaces. IO helper macros (`BCMASP_IO_MACRO`, `BCMASP_CORE_IO_MACRO`) generate relaxed read/write accessors for both per-interface and shared blocks.
- Dependencies: pulls in netdevice, phylib, ethtool UAPI, page-pool helpers, and 64-bit IO helpers. It is the glue layer for all three ASP source files.
- Integration role: this header is both the hardware register map and the internal API contract for the whole ASP driver stack.
- Risks: duplicated macro definitions exist in the RX filter block (`ASP_RX_FILTER_MDA_CFG/PAT/MSK` are defined twice). Descriptor flag semantics are documented in comments but require careful attention to bit ownership between RX and TX. Shared arrays (`mda_filters`, `net_filters`) are small fixed resources and a likely source of corner cases.
- Study notes: the driver uses two DMA models simultaneously: descriptor rings (`tx_spb_cpu`, `rx_edpkt_cpu`) and a separate streaming RX ring buffer (`rx_ring_cpu`/`rx_ring_dma`). `struct bcmasp_pkt_offload` is a hardware command header prepended to SKBs for TX checksum/offload.
