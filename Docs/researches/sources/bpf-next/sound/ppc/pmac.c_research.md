# Research: sources/bpf-next/sound/ppc/pmac.c

Source group: `group-004261-f7c084300ef7`
Grouped report: `Docs/researches/groups/group-004261-f7c084300ef7_research.md`

## `sources/bpf-next/sound/ppc/pmac.c`
- Purpose: shared PowerMac ALSA core: hardware detection, DBDMA setup, PCM streaming, interrupts, beep DMA support, resource mapping, and suspend/resume.
- Important symbols: `snd_pmac_new()` detects hardware, maps MMIO/DBDMA, allocates command rings, and registers IRQs; `snd_pmac_pcm_prepare/trigger/pointer()` implement duplex PCM on DBDMA; `snd_pmac_pcm_update()` advances periods from IRQ context and handles `DEAD` DMA via `emergency_dbdma`.
- Dependencies: OF/device-tree APIs, PCI/mac-io lookup, DBDMA registers, ALSA PCM/device core, chip-specific callbacks in `struct snd_pmac`.
- Integration role: foundation used by `powermac.c` and all chip-specific backends (`awacs`, `burgundy`, `daca`, visible declarations for tumbler). It owns stream state, buffer commands, automute controls, and low-level power control.
- Risks: hardware detection is platform-fragile and model-specific. The `emergency_dbdma` global is shared process-wide. Stream constraint coupling is manual through `cur_freqs`/`cur_formats`, with some more precise hw rules left disabled.
- Study notes: sample-rate support is extracted from device tree when present; Tumbler/Snapper force a 44.1 kHz table here. PCM uses cyclic DBDMA command lists rather than per-period reprogramming.
