# Research: sources/bpf-next/sound/soc/codecs/rt5514-spi.c

Source group: `group-004305-a672ba11c147`
Grouped report: `Docs/researches/groups/group-004305-a672ba11c147_research.md`

## `sources/bpf-next/sound/soc/codecs/rt5514-spi.c`
SPI-side helper/PCM driver for RT5514 DSP capture. This is not the main codec control driver; it exposes a DSP memory buffer as a capture PCM and exports SPI burst read/write helpers for firmware and buffer access.

Important symbols/configuration:
- Global `rt5514_spi` stores the single SPI device instance; helper APIs use it implicitly.
- `struct rt5514_dsp` tracks DSP circular-buffer addresses, consumer offset, delayed copy work, and active PCM substream.
- `rt5514_spi_copy_work()` polls DSP write pointer, copies one ALSA period at a time from DSP SRAM via `rt5514_spi_burst_read()`, handles wraparound, updates `dma_offset`, and calls `snd_pcm_period_elapsed()`.
- `rt5514_spi_burst_read()` / `rt5514_spi_burst_write()` implement the device’s odd burst protocol and byte-order reversal in 8-byte blocks.

Dependencies and integration:
- Registers a standalone component/DAI named `rt5514-dsp-cpu-dai` for capture-only DSP audio at 16 kHz mono.
- Used by `rt5514.c` when DSP firmware loading or calibration needs SPI access.
- Depends on `rt5514-spi.h` for address constants and SPI command IDs.

Risks:
- `rt5514_spi` is global, so multiple instances are not supported safely.
- `rt5514_spi_burst_read()` returns `int` but semantically uses boolean success/failure; callers treat nonzero as success.
- Delayed-work polling every 5 jiffies plus IRQ-triggered scheduling can create subtle timing/load issues.
- The driver assumes transfer lengths are multiples of 8; no enforcement except comments and loop structure.

Study notes:
- The DSP ring buffer layout is device-driven via readable base/limit/wp registers rather than fixed constants.
- This file is more “transport + PCM shim” than codec control.
