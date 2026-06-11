# Research: sources/bpf-next/sound/isa/gus/gus_dma.c

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/gus/gus_dma.c`
- Implements GF1 DRAM DMA queueing and interrupt-driven transfer chaining for PCM and synth clients.
- Key pieces are `snd_gf1_dma_program()` for hardware programming, `snd_gf1_dma_next_block()` for priority selection (PCM before synth), `snd_gf1_dma_interrupt()` for completion/ack/restart, and `snd_gf1_dma_transfer_block()` for enqueueing.
- Depends on GF1 register helpers from `gus_io.c`, ALSA ISA DMA helpers, and shared `struct snd_gus_card` queue state protected by `dma_lock` and `dma_mutex`.
- Integration role: shared service used by PCM upload logic and synth sample loading; `snd_gf1_dma_init/done/suspend` manage handler installation and queue teardown.
- Risks/study notes: address translation differs for 8-bit vs 16-bit ISA DMA and enhanced mode; bad alignment or teardown races would manifest as broken sample uploads. The queue is manually managed with heap-allocated blocks and callback-based completion.
