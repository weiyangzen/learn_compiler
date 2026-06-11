# Research: sources/bpf-next/sound/pci/aw2/aw2-alsa.c

Source group: `group-004238-9c5d04f4cbe7`
Grouped report: `Docs/researches/groups/group-004238-9c5d04f4cbe7_research.md`

## `sources/bpf-next/sound/pci/aw2/aw2-alsa.c`
Purpose: ALSA-facing Audiowerk2 PCI driver: probe, card setup, PCM devices, capture-route control, and interaction with the SAA7146 backend.

Important symbols/configuration: `struct aw2`, `struct aw2_pcm_device`, `snd_aw2_create()`, `snd_aw2_probe()`, playback/capture PCM callbacks, `snd_aw2_new_pcm()`, and `aw2_control` for analog/digital capture route.

Dependencies: PCI core, ALSA core/PCM/control APIs, and the backend in `aw2-saa7146.*`.

Integration role: top-level module entry point. It allocates the ALSA card, maps BAR0, initializes the backend, creates three PCM devices, and exposes one capture-route selector.

Risks: fixed 44.1 kHz-only hardware descriptions. `devm_request_irq()` is called with `pci->irq` before `chip->irq` is updated, but that matches the real IRQ source; the later assignment is only bookkeeping. Playback/capture callbacks do not implement `hw_params` because the backend directly uses ALSA-managed contiguous buffers and runtime DMA fields at prepare time.

Study notes: there are separate PCM devices for analog playback, digital playback, and capture rather than one multiplexed device. Synchronization uses `mutex` for prepare paths and `spinlock` for trigger paths.
