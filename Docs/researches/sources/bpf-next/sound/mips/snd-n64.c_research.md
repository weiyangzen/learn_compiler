# Research: sources/bpf-next/sound/mips/snd-n64.c

Source group: `group-004232-b4b54cde4082`
Grouped report: `Docs/researches/groups/group-004232-b4b54cde4082_research.md`

## `sources/bpf-next/sound/mips/snd-n64.c`
Purpose: built-in ALSA playback driver for Nintendo 64 audio interface hardware.

Important symbols/configuration: `struct n64audio` owns AI/MI register bases, a private coherent ring buffer, and single-channel PCM state. `n64audio_push()` feeds the hardware’s double-buffered DMA engine from that private ring. `n64audio_isr()` acknowledges MI AI interrupts, advances `pos`, notifies ALSA, and queues the next period. `hw_rule_period_size()` enforces a non-power-of-two period-size rule to avoid documented DMA errata. `n64audio_pcm_prepare()` derives AI DAC/bitclock divisors from `runtime->rate`.

Dependencies: platform MMIO resources, MI/AI register interface, ALSA PCM/card APIs, DMA coherent memory, and platform IRQ registration.

Integration role: standalone playback-only ALSA driver for N64, with one PCM device and no mixer. The private ring buffer exists solely to absorb the hardware’s “one period behind” double buffering while keeping ALSA’s pointer model sane.

Risks: hardware timing assumptions are explicit: IRQ fires a period late, the core only tolerates one-period distance, and the workaround depends on keeping two hardware buffers queued. The period-size constraint is subtle and tied to DMA alignment behavior. There is no remove callback and the driver is intentionally built-in only.

Study notes: this file is short but very hardware-specific. The comments around `n64audio_push()` and `hw_rule_period_size()` explain most of the non-obvious design.
