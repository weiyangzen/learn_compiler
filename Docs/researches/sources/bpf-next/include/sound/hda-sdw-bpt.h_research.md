# Research: sources/bpf-next/include/sound/hda-sdw-bpt.h

Source group: `group-003850-cca495d3c5ef`
Grouped report: `Docs/researches/groups/group-003850-cca495d3c5ef_research.md`

## `sources/bpf-next/include/sound/hda-sdw-bpt.h`
- Purpose: conditional interface for HDA SoundWire BPT operations.
- Important symbols/configuration: `hda_sdw_bpt_open()`, `hda_sdw_bpt_send_async()`, `hda_sdw_bpt_wait()`, `hda_sdw_bpt_close()`, `hda_sdw_bpt_get_buf_size_alignment()`; config-disabled versions emit `WARN_ONCE` and return `-EOPNOTSUPP`.
- Dependencies: includes `<linux/device.h>` and forward-declares `struct hdac_ext_stream` and `struct snd_dma_buffer`.
- Integration role: optional helper layer for opening paired TX/RX streams with DMA bandwidth and BDL sizing details.
- Risks: callers must handle the config-disabled path explicitly. The API exposes raw byte counts and DMA bandwidth, so sizing/alignment bugs are plausible.
- Study notes: this is a feature-gated transport helper, not generic PCM logic.
