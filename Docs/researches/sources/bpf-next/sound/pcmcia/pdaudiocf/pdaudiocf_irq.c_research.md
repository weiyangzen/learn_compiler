# Research: sources/bpf-next/sound/pcmcia/pdaudiocf/pdaudiocf_irq.c

Source group: `group-004261-f7c084300ef7`
Grouped report: `Docs/researches/groups/group-004261-f7c084300ef7_research.md`

## `sources/bpf-next/sound/pcmcia/pdaudiocf/pdaudiocf_irq.c`
- Purpose: top-half/bottom-half IRQ handling plus PCM data extraction from the card SRAM/FIFO into the ALSA capture buffer.
- Important symbols: `pdacf_interrupt()` filters stale/config/suspend states, checks `ISR`, reports overruns, optionally wakes the threaded handler, and triggers `snd_ak4117_check_rate_and_errors()`. `pdacf_threaded_irq()` drains data, updates ring pointers, and calls `snd_pcm_period_elapsed()`.
- Dependencies: raw port I/O (`inw`), AK4117 rate/error handling, ALSA PCM runtime state, and `struct snd_pdacf` format fields filled by PCM prepare.
- Integration role: this is the runtime data path for capture; `pdacf_transfer()` dispatches to format-specific helpers using `pcm_sample`, `pcm_frame`, `pcm_channels`, `pcm_swab`, `pcm_little`, and `pcm_xor`.
- Risks: transfer logic depends on many precomputed format fields being coherent. Size estimation from `WDP-RDP` and the `if (size > 64) size -= 32;` heuristic is hardware-specific and non-obvious. The top half returns `IRQ_HANDLED` even for ignored states, which may mask shared-IRQ diagnostics.
- Study notes: 24-bit packed formats have dedicated byte emitters; 16/32-bit paths operate on `u16`/`u32` views directly. Mono paths discard extra reads to match device framing.
