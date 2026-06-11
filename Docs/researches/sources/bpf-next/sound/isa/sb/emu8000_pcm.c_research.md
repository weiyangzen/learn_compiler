# Research: sources/bpf-next/sound/isa/sb/emu8000_pcm.c

Source group: `group-004230-f65226c342c4`
Grouped report: `Docs/researches/groups/group-004230-f65226c342c4_research.md`

## `sources/bpf-next/sound/isa/sb/emu8000_pcm.c`
- Purpose: software PCM playback emulation backed by EMU8000 wavetable DRAM and voices.
- Important symbols: `struct snd_emu8k_pcm`, DRAM reservation helpers, timer-based period engine `emu8k_pcm_timer_func()`, PCM ops (`open`, `hw_params`, `prepare`, `trigger`, `pointer`, `copy`, `fill_silence`), and `snd_emu8000_pcm_new()`.
- Dependencies: low-level EMU8000 register API, EMUX voice locking, ALSA PCM core, `snd_util_mem_alloc` for DRAM-backed buffers.
- Integration role: exposes a playback-only PCM device on top of wavetable hardware for cards with EMU8000 RAM, separate from the sequencer synth path.
- Risks: period advancement is timer-polled (`jiffies + 1`), not interrupt-driven, so timing accuracy depends on HZ and scheduling latency. Data movement directly writes EMU8000 DRAM from copy callbacks and may return `-EAGAIN` on pending signals. DRAM/voice reservation is global within the chip and can contend with synth use.
- Study notes: interleaved mode uses left/right DMA channels; the optional non-interleaved path is compiled out by default and explicitly described as problematic.
