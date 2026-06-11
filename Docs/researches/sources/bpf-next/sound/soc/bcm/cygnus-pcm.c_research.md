# Research: sources/bpf-next/sound/soc/bcm/cygnus-pcm.c

Source group: `group-004268-a771cc51d1c8`
Grouped report: `Docs/researches/groups/group-004268-a771cc51d1c8_research.md`

## `sources/bpf-next/sound/soc/bcm/cygnus-pcm.c`
- Purpose: Cygnus PCM engine for the Broadcom audio block; programs MMIO ring-buffer registers, unmasks per-port IRQs, and advances ALSA periods from freemark/fullmark interrupts.
- Key symbols/config: large register-offset table for source/destination ring buffers plus ESR/R5F interrupt registers; `ringbuf_set_initial()` encodes playback “full” vs capture “empty” by toggling bit 31; `cygnus_pcm_hw` allows `S16_LE`/`S32_LE`, 256-byte step size, 2-8 periods.
- Integration/risks/study: depends on `cygnus-ssp.h` state (`struct cygnus_audio`, `struct cygnus_aio_port`, `ringbuf_regs`) and is registered from `cygnus_ssp_probe()`. `cygnus_pcm_prepare()` ignores the return from `configure_ringbuf_regs()`, IRQ handlers assume `play_stream`/`capture_stream` are populated for any asserted port, and only start/resume/stop/suspend triggers are implemented.
