# Research: sources/bpf-next/drivers/irqchip/irq-renesas-rzt2h.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-renesas-rzt2h.c`
- Purpose: Renesas RZ/T2H ICU hierarchical irqchip handling multiple interrupt classes across non-secure and secure register spaces, plus exported DMA request routing.
- Important symbols: `rzt2h_icu_register_dma_req()` programs `DMACn_RSSELi`; `rzt2h_icu_irq_to_offset()` maps logical IRQ numbers to NS vs S register bases; `rzt2h_icu_irq_set_type()` programs `PORTNF_MD`; `rzt2h_icu_set_type()` restricts non-IRQ/SEI sources to rising-edge only.
- Dependencies/config: two MMIO resources (`base_ns`, `base_s`), hierarchical irqdomain with cached parent `fwspec[]`, runtime PM, raw spinlock for shared register writes.
- Integration role: forwards every ICU source to a parent interrupt described in DT while locally programming selectable IRQn/SEI trigger modes; also exposes DMA request selection API to other drivers.
- Risks: register-space split is encoded in hwirq ranges, so range mistakes will program the wrong base; exported DMA API assumes the ICU platform device stays alive and accessible; non-IRQ sources silently reject anything except rising edge.
- Study notes: the main thing to remember is that “IRQ type” here refers to several disjoint source groups with different configurability.
