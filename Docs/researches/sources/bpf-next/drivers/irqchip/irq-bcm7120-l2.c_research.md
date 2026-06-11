# Research: sources/bpf-next/drivers/irqchip/irq-bcm7120-l2.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-bcm7120-l2.c`
- Purpose: Broadcom BCM7120/3380-style L2 interrupt controller driver built on generic chips, supporting one or more parent IRQs and different register layouts.
- Important symbols: `bcm7120_l2_intc_data` stores per-word register bases/offsets, forward masks, wake capability, and per-parent `bcm7120_l1_intc_data` mapping masks.
- Core flow: each parent IRQ is chained to `bcm7120_l2_intc_irq_handle()`, which scans all words and masks visible status through both generic-chip `mask_cache` and the parent-specific `irq_map_mask[]` so shared handlers only dispatch their assigned subset.
- Layout support: `bcm7120_l2_intc_iomap_7120()` handles a packed single-window layout and requires a valid `brcm,int-map-mask`; `..._3380()` handles separate enable/status windows per word.
- Integration: allocates a linear domain and one generic chip per word, programs mask register offsets, applies optional `brcm,int-fwd-mask`, and wires suspend/resume through `gc->suspend`/`gc->resume`.
- Risks/study notes: probe uses several DT properties with strict sizes; cleanup unwinds MMIO mappings but not parent chained state explicitly; wake semantics depend on `gc->wake_active` maintained by generic-chip helpers.
