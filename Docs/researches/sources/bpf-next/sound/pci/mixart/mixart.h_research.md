# Research: sources/bpf-next/sound/pci/mixart/mixart.h

Source group: `group-004252-5e210d130ed3`
Grouped report: `Docs/researches/groups/group-004252-5e210d130ed3_research.md`

## `sources/bpf-next/sound/pci/mixart/mixart.h`
- Purpose: main shared type/constant header for the miXart driver.
- Important symbols/configuration: manager state `struct mixart_mgr`; per-card state `struct snd_mixart`; `struct mixart_stream`, `struct mixart_pipe`, `struct mixart_uid`; stream/PCM constants like `MIXART_PLAYBACK_STREAMS`, `MIXART_CAPTURE_STREAMS`, `MIXART_PCM_ANALOG`, `MIXART_PCM_DIGITAL`.
- Dependencies: ALSA PCM types, Linux mutex/IRQ types, PCI-visible DMA buffers through `struct snd_dma_buffer`.
- Integration role: defines the in-memory contract shared by `mixart.c`, `mixart_core.c`, `mixart_hwdep.c`, and `mixart_mixer.c`, especially manager-global synchronization and per-stream bookkeeping used by IRQ updates.
- Notable design choices: one `mixart_mgr` owns PCI resources, mailbox state, firmware state, and up to four ALSA cards; `buffer_id` bitfields encode card/PCM/capture/substream identity for timer notifications.
- Risks: manager aggregates a lot of mutable global state (`pending_event`, `msg_fifo`, `sample_rate`, `ref_count_rate`, mixer state) with several mutexes; correctness depends on consistent locking discipline across files.
- Study notes: understand this header first; most later code becomes readable once the manager/card/pipe/stream relationships are clear.
