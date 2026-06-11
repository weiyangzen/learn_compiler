# Research: sources/bpf-next/drivers/net/ethernet/sun/sunqe.c

Source group: `group-002662-d4a599285c78`
Grouped report: `Docs/researches/groups/group-002662-d4a599285c78_research.md`

## `sources/bpf-next/drivers/net/ethernet/sun/sunqe.c`
- SBUS-only QuadEthernet/QEC driver implementing shared-controller setup plus per-channel MACE NIC handling: reset, ring init, RX/TX, multicast filter programming, IRQ servicing, and OF/platform probe/remove.
- Important functions: `qec_global_reset()`, `qe_stop()`, `qe_init()`, `qe_rx()`, `qe_tx_reclaim()`, `qe_start_xmit()`, `qe_set_multicast()`, `qec_interrupt()`, `get_qec()`, and `qec_ether_init()`.
- Dependencies: `sunqe.h`, SBUS/OF/SPARC helpers, coherent DMA, `net_device` APIs, and the AMD MACE programming model encoded in the header.
- Integration role: binds child `"qe"` nodes to a shared parent QEC controller, allocates one `net_device` per channel, and multiplexes all child interrupts through a single parent IRQ handler.
- Concrete risks visible here: ring indexing is inconsistent with the header definitions because `NEXT_TX/NEXT_RX` wrap at 256 while availability logic uses size 16 semantics; `qe_set_multicast()` can set `MREGS_MCONFIG_PROMISC` but never explicitly clears it on later non-promisc updates; error recovery calls back into `qe_init()` from IRQ context, so reset paths are performance-critical.
