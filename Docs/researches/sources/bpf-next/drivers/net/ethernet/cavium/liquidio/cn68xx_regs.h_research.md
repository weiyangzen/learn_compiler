# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn68xx_regs.h

Source group: `group-002423-1d8a899681d0`
Grouped report: `Docs/researches/groups/group-002423-1d8a899681d0_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/cn68xx_regs.h`
- Purpose: supplement to CN66xx register definitions containing CN68xx-specific registers and masks.
- Important symbols: `CN68XX_SLI_IQ_PORT_PKIND`, `CN68XX_SLI_TX_PIPE`, and `CN68XX_INTR_PIPE_ERR`.
- Dependencies: relies on `CN6XXX_IQ_OFFSET` from the shared CN66xx register header.
- Integration role: carries the small variant-specific hardware ABI needed by the CN68xx backend without duplicating the much larger CN66xx map.
- Risks: small but essential; incorrect `TX_PIPE` programming would alter pipe count assignment for output queues.
- Study notes: use only together with `cn66xx_regs.h`; alone it is intentionally incomplete.
