# Research: sources/bpf-next/sound/hda/core/stream.c

Source group: `group-004227-dfb01a7435e4`
Grouped report: `Docs/researches/groups/group-004227-dfb01a7435e4_research.md`

## `sources/bpf-next/sound/hda/core/stream.c`
- Purpose: Core HD-audio stream state machine and DMA programming: assign/release streams, program BDLs, setup/reset/start/stop streams, synchronize multi-stream triggers, and manage optional SPIB/DRSM/DSP-loader paths.
- Important symbols: `snd_hdac_stream_init()`, `snd_hdac_stream_setup()`, `snd_hdac_stream_reset()`, `snd_hdac_stream_start()/stop()`, `snd_hdac_stream_assign()/release()`, BDL builders `setup_bdle()` and `snd_hdac_stream_setup_periods()`, sync helpers `snd_hdac_stream_timecounter_init()`, `snd_hdac_stream_sync_trigger()`, `snd_hdac_stream_sync()`, optional DSP helpers under `CONFIG_SND_HDA_DSP_LOADER`.
- Dependencies/config: Uses HDA stream registers (`SD_*`, `INTCTL`, `WALLCLK`), DMA buffers/sgbuf, PCM/compress runtimes, tracepoints, optional SPB/DRSM caps, and modern kernel guard macros.
- Integration role: This is the core transport layer under PCM/compress HDA drivers; callers fill format/buffer fields, then this file turns them into controller register programming and lifecycle transitions.
- Risks: BDL setup is sensitive to fragment sizing and `AZX_MAX_BDL_ENTRIES`; too many SG splits or 4K alignment constraints fail setup. Sync loops are polling-based and may force reset on stop timeout. Assignment uses a heuristic key and optional reverse ordering for codec quirks.
- Study notes: The comments define an implicit state model (`unused -> opened -> prepared -> running`). `snd_hdac_stream_setup()` also calculates period timing metadata (`period_wallclk`, negative-delay threshold) used elsewhere.
