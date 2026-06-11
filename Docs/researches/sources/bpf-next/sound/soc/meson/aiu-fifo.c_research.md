# Research: sources/bpf-next/sound/soc/meson/aiu-fifo.c

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/aiu-fifo.c`
- Purpose: Generic AIU playback FIFO support: DMA window programming, pointer reporting, trigger enable, IRQ handling, and managed DMA buffer allocation.
- Important symbols: `struct aiu_fifo` usage via per-DAI DMA data; `aiu_fifo_hw_params()` writes start/read/end and mask registers; `aiu_fifo_isr()` only signals `snd_pcm_period_elapsed()`.
- Dependencies/integration: Backing helper for both I2S and SPDIF FIFO drivers; depends on `snd_soc_component_*` register access and basic clock/IRQ APIs.
- Risks/study notes: Pointer calculation assumes the hardware read pointer stays within the programmed ring window and monotonically advances modulo ALSA buffer. IRQs are requested per substream, so repeated open/close pairing must stay strict.
