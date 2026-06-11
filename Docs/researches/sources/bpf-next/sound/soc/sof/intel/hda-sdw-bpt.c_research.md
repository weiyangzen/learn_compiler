# Research: sources/bpf-next/sound/soc/sof/intel/hda-sdw-bpt.c

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/hda-sdw-bpt.c`
- Purpose/Integration: Adds HDA DMA helpers for SoundWire BPT/BRA transfers, including paired TX/RX stream setup, chain-DMA IPC4 orchestration, SoundWire `PCMSyCM` channel mapping, async start, completion wait, and teardown.
- Key symbols/deps/risks/study notes: `chain_dma_trigger()` emits `SOF_IPC4_GLB_CHAIN_DMA` messages; `hda_sdw_bpt_dma_prepare()` may boot DSP on demand, prepares CL-format streams through `hda_data_stream_prepare()`, decouples host/link DMA when DSP is active, and programs link stream IDs for playback; `hda_sdw_bpt_get_buf_size_alignment()` derives alignment from bandwidth, 192 kHz, 32-bit slots, and FIFO alignment. Risks: IPC4-only chain DMA support, open/close has multi-step rollback paths, TX/RX mapping assumes PDI0/PDI1, and completion wait logic depends on IOC and DMA position reaching zero within a generous but finite timeout.
