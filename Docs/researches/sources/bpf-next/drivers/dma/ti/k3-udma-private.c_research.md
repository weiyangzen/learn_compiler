# Research: sources/bpf-next/drivers/dma/ti/k3-udma-private.c

Source group: `group-001274-3d53fee17b98`
Grouped report: `Docs/researches/groups/group-001274-3d53fee17b98_research.md`

## `sources/bpf-next/drivers/dma/ti/k3-udma-private.c`
- Purpose: exports a thin ABI layer over core `k3-udma.c` internals so the glue layer can manipulate reserved channels, flows, PSI-L pairing, ringacc access, runtime registers, and IRQ mapping.
- Important symbols: `of_xudma_dev_get()`, `xudma_navss_psil_pair/unpair()`, `xudma_*chan_get/put()`, `xudma_rflow_get/put()`, `xudma_*_get_id()`, `xudma_*rt_read/write()`, `xudma_is_pktdma()`, `xudma_pktdma_*flow_get_irq()`.
- Dependencies: this file is not standalone; it is text-included from `k3-udma.c`, so it directly uses private structs (`struct udma_dev`, `struct udma_tchan`, etc.) and static helpers like `__udma_reserve_tchan()` and `navss_psil_pair()`.
- Integration role: defines the symbol surface consumed by `k3-udma-glue.c` while avoiding full public exposure of all core internals in headers.
- Risks: resource `put()` wrappers for tchan/rchan directly clear bitmap bits with minimal validation; correctness depends on higher layers not double-freeing or mixing ownership. `of_xudma_dev_get()` also couples probe ordering to platform-device drvdata population and returns `-EPROBE_DEFER` in multiple cases.
- Study notes: `xudma_rflow_is_gp()` interprets the GP-flow map inversely (`0` means GP/assignable), and PKTDMA IRQ numbers are MSI indices derived from SoC-specific OES offsets rather than ring IRQs.
