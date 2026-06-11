# Research: sources/bpf-next/sound/pci/asihpi/asihpi.c

Source group: `group-004235-3f5d1b3fe6c2`
Grouped report: `Docs/researches/groups/group-004235-3f5d1b3fe6c2_research.md`

## `sources/bpf-next/sound/pci/asihpi/asihpi.c`
- ALSA frontend for AudioScience HPI-based PCI adapters. It bridges the vendor HPI object model into ALSA PCM, ALSA mixer controls, proc info, and an optional hwdep ioctl interface.
- Main card state is `struct snd_card_asihpi`; per-stream state is `struct snd_card_asihpi_pcm`. Important module/config knobs are `index[]`, `id[]`, `enable[]`, `enable_hpi_hwdep`, `adapter_fs`, and the build-info string. The card also caches sample-clock source metadata in `struct clk_cache`.
- The PCM path is split between true host-DMA mode and a software-fed timer/interrupt mode. `hpi_stream_host_buffer_attach/detach()` expose HPI bus-master buffers when supported; otherwise `snd_card_asihpi_timer_function()` manually moves data with `hpi_outstream_write_buf()` / `hpi_instream_read_buf()`, tracks host/DMA offsets, predicts the next wakeup, and calls `snd_pcm_period_elapsed()`.
- Grouped start/stop is mapped from ALSA linked substreams into HPI stream grouping through `snd_card_asihpi_trigger()` and `hpi_stream_group_add/reset()`. Interrupt-capable hardware uses `snd_card_asihpi_pcm_int_start/stop()` plus `snd_card_asihpi_isr()`; polling hardware uses timer callbacks instead.
- Mixer/control integration is highly dynamic. `snd_card_asihpi_mixer_new()` enumerates HPI controls at runtime and translates them into ALSA controls for volume, level, mux, channel mode, meter, sample clock, tuner, and AES/EBU. Naming is synthesized from HPI source/destination node metadata by `asihpi_ctl_init()`.
- Dependencies are heavy on the internal HPI stack (`hpi_internal.h`, `hpicmn.h`, `hpimsginit.h`, `hpioctl.h`) plus normal ALSA core/control/pcm/hwdep APIs. Probe first calls `asihpi_adapter_probe()`, then builds the ALSA card around the low-level adapter handle.
- Risks/study notes: this file has two execution models and a lot of manual ring-buffer math, so timer/IRQ behavior is the main place to study first. Many HPI errors are logged via `hpi_handle_error()` but not always converted into ALSA failures. Control names are generated dynamically and can truncate. Capability probing (`can_dma`, grouping, MRX, interval, channel counts) materially changes ALSA constraints and runtime behavior.
