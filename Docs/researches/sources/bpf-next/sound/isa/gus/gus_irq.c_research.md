# Research: sources/bpf-next/sound/isa/gus/gus_irq.c

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/gus/gus_irq.c`
- Top-level GF1 interrupt dispatcher.
- Reads `reg_irqstat`, loops up to 100 times draining pending sources, and fans out to MIDI in/out, per-voice wave/volume IRQs, timers, and DMA read/write handlers.
- Voice IRQ handling walks the chip’s voice IRQ register until quiescent, tracks already-serviced voices to avoid duplicate handling, and force-stops “lost” voices that are no longer marked in use.
- Integration role: installed by board drivers as the shared IRQ backend; debug builds also expose per-source statistics via procfs (`gusirq`).
- Risks/study notes: nested handler correctness depends on other modules setting default/custom callbacks properly; returning `IRQ_NONE` after loop exhaustion can hide partially handled storms.
