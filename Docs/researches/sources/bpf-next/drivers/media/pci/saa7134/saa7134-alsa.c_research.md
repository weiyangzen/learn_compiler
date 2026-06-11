# Research: sources/bpf-next/drivers/media/pci/saa7134/saa7134-alsa.c

Source group: `group-002171-cd366ac12f32`
Grouped report: `Docs/researches/groups/group-002171-cd366ac12f32_research.md`

## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-alsa.c`

Purpose: ALSA capture support for SAA713x PCI media devices. It binds the saa7134 DMA-audio path into ALSA PCM/mixer APIs, installs a shared IRQ handler, allocates DMA-visible buffers using the driver’s V4L paging helpers, and exposes one capture-only PCM device plus mixer/capture-source controls.

Important symbols/configuration:
- `index[]`, `enable[]`: module parameters controlling ALSA card numbering/enabling.
- `snd_card_saa7134_t`: per-card state, including ALSA card handle, mixer state, selected capture source, PCI/device pointers, and mute restoration.
- `snd_card_saa7134_pcm_t`: per-open PCM runtime glue.
- `snd_card_saa7134_capture_ops`: ALSA callbacks for open/close/hw_params/hw_free/prepare/trigger/pointer/page.
- `snd_card_saa7134_capture`: hard-coded hardware capabilities; notably rate is fixed to `32000` Hz only.
- `snd_saa7134_volume_*` and `snd_saa7134_capsrc_*`: mixer controls for per-source “Video/Line Volume” and mutually active capture-source switches.
- `saa7134_alsa_init` / `saa7134_alsa_exit`: late module init/exit; wires global `saa7134_dmasound_init/exit` hooks into the core driver.

Dependencies/integration:
- Relies heavily on core saa7134 internals from `saa7134.h` and register macros from `saa7134-reg.h`: `dev->dmasound`, `dev->slock`, `saa7134_set_dmabits`, `saa7134_pgtable_*`, `saa7134_tvaudio_setmute`, register accessors.
- IRQ path is shared with the main PCI device IRQ via `devm_request_irq(..., IRQF_SHARED, ..., &dev->dmasound)`.
- ALSA runtime DMA memory is not allocated by ALSA; `hw_params` forces `runtime->dma_area` to the driver’s own vmalloc/scatterlist/pgtable-backed DMA buffer.
- Chip-specific programming diverges for `SAA7134` vs `SAA7133/7135` in both capture-source routing and format programming.

Behavior notes:
- DMA completion handling (`saa7134_irq_alsa_done`) advances alternating hardware blocks, tracks `read_count/read_offset`, detects overruns, and signals `snd_pcm_period_elapsed`.
- `prepare` computes sample-format/channel register values, programs audio DMA registers, stores `runtime->rate`, and reasserts the selected capture source.
- `open` seeds `dev->dmasound.input` from `dev->input->amux`, unmutes TV audio if needed, and constrains periods to even integers.
- `close` restores mute state if ALSA temporarily cleared it.

Risks/study notes:
- Period accounting is unusual: `snd_pcm_period_elapsed()` is triggered in IRQ when `read_count >= period_bytes`, but `read_count` is decremented later in `pointer()`. That couples correctness to ALSA polling/callback timing more tightly than typical drivers.
- `pointer()` updates shared DMA counters without taking `dev->slock`, while IRQ updates them under lock; this is a concurrency hotspot worth checking in the core driver’s expectations.
- Declared capability `period_bytes_min = 64` disagrees with `hw_params` rejecting `period_size < 0x100`.
- Volume control logic intentionally mirrors channels, but the left/right rewrite flow is odd and can store asymmetric values after board-specific overrides (for example tuner source forces `left = 20` only).
- Capture-source controls cannot truly deactivate the current source; writing both channels to `0` leaves the previous active source selected.
- No tests are visible here; validation would need runtime exercise against IRQ cadence, overrun handling, and source-switch behavior on both chip families.
