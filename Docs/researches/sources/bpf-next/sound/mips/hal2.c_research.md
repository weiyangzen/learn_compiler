# Research: sources/bpf-next/sound/mips/hal2.c

Source group: `group-004232-b4b54cde4082`
Grouped report: `Docs/researches/groups/group-004232-b4b54cde4082_research.md`

## `sources/bpf-next/sound/mips/hal2.c`
Purpose: ALSA platform driver for SGI HAL2 audio hardware using HPC3 PBUS DMA and HAL2 indirect registers.

Important symbols/configuration: `struct snd_hal2` owns mapped register blocks and separate DAC/ADC `hal2_codec` state. `hal2_i_read32()/write16()/write32()/setbit16()/clearbit16()` implement indirect register access. `hal2_compute_rate()`, `hal2_set_dac_rate()`, and `hal2_set_adc_rate()` program the Bresenham clocks. `hal2_setup_*`, `hal2_start_*`, `hal2_stop_*`, and DMA descriptor allocation/free functions build the streaming engine. PCM uses `snd_pcm_indirect` with `*_ack()` transfer callbacks instead of direct DMA to user buffers. `hal2_probe()`/`hal2_create()` register the card and wire IRQ/resource state.

Dependencies: SGI HPC3/IP22 register definitions, DMA mapping APIs, ALSA PCM/control/platform-driver helpers, and constants from local `hal2.h`.

Integration role: full standalone ALSA driver for SGI HAL2 systems, providing one playback and one capture stream plus simple mixer controls for headphone output and mic gain.

Risks: the driver relies on noncoherent DMA buffers plus explicit syncs; missing sync points would corrupt audio. Descriptor rings are manually built and self-linked, so off-by-one mistakes would be severe. Rate selection is approximate and tied to 44.1/48 kHz master families. Resource cleanup is asymmetric in places: `hal2_create()` requests IRQ before detection and frees manually on some failures.

Study notes: the key architecture is “indirect register programming + PBUS DMA + ALSA indirect PCM.” The `HAL2_PBUS_DMACFG` comment documents hardware expectations, but the implementation ultimately writes a hardcoded magic value `0x8208844`.
