# Research: sources/bpf-next/drivers/irqchip/irq-csky-apb-intc.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-csky-apb-intc.c`
- Purpose: C-SKY APB interrupt controller support for three related layouts: GX6605S 64-IRQ, simple C-SKY 64-IRQ, and dual APB 128-IRQ.
- Important symbols: shared `root_domain`, `reg_base`, `nr_irq`; register programming helpers `ck_set_gc()`, `build_channel_val()`, `setup_irq_channel()`.
- Core flow: common init creates a root linear domain with generic chips. Architecture handlers (`gx_irq_handler`, `ck_irq_handler`) repeatedly read pending registers and dispatch the highest set bit until quiescent.
- Configuration differences: GX variant uses separate enable and mask registers plus reversed channel magic `0x03020100`; CK variant enables the controller through `CK_INTC_ICR` and uses magic `0x00010203`; dual mode extends handling to a second 64-line bank at `CK_INTC_DUAL_BASE`.
- Pulse support: if DT sets `csky,support-pulse-signal`, unmasking switches to `irq_ck_mask_set_bit()`, which also clears the latched interrupt flag register (`mask - 8`) to support pulse-triggered lines.
- Risks/study notes: global `nr_irq` is mutated before dual init, so instances are not independent; handler order services high-numbered groups first; domain is root-only and rejects a parent controller.
