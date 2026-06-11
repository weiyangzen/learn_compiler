# Research: sources/bpf-next/sound/pcmcia/pdaudiocf/pdaudiocf_pcm.c

Source group: `group-004261-f7c084300ef7`
Grouped report: `Docs/researches/groups/group-004261-f7c084300ef7_research.md`

## `sources/bpf-next/sound/pcmcia/pdaudiocf/pdaudiocf_pcm.c`
- Purpose: ALSA PCM capture interface for PDAudioCF, including SRAM draining, hardware-format programming, and trigger logic.
- Important symbols: `pdacf_pcm_clear_sram()` empties device SRAM until RDP==WDP; `pdacf_pcm_prepare()` derives byte order/swab/xor/sample width and programs FPGA + AK4117 format; `pdacf_pcm_trigger()` toggles `PDAUDIOCF_RECORD` and validates external rate/lock.
- Dependencies: ALSA PCM APIs, AK4117 status/register helpers, FPGA register accessors, and format predicates like `snd_pcm_format_little_endian()`.
- Integration role: installs capture-only PCM ops in `snd_pdacf_pcm_new()`, vmalloc-manages the DMA buffer, and connects AK4117 controls via `snd_ak4117_build()`.
- Risks: `pcm_xor` is only conditionally set for unsigned formats and later masked for 24-bit; correctness relies on prior state being sane. Trigger start rejects capture if AK4117 reports unlock or rate mismatch, making external clock state part of stream start semantics.
- Study notes: supported formats include `S16`, packed `S24_3`, and `S32`, but `S32` is treated as 24-bit-on-wire with 4-byte in-memory frames. Buffer/period sizes are large because the card captures through SRAM and threaded IRQ draining.
