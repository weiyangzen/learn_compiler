# Research: sources/bpf-next/sound/pci/cs5535audio/cs5535audio.h

Source group: `group-004242-3e0779cc71dc`
Grouped report: `Docs/researches/groups/group-004242-3e0779cc71dc_research.md`

## `sources/bpf-next/sound/pci/cs5535audio/cs5535audio.h`
Purpose: shared register map, bit definitions, DMA descriptor layout, device state structs, and optional OLPC hook declarations for the CS5535 audio driver. Important symbols/configuration: raw port I/O helpers `cs_read*/cs_write*`; ACC register offsets (`ACC_CODEC_CNTL`, `ACC_BM0_PRD`, etc.); codec/DMA bitfields (`CMD_NEW`, `STS_NEW`, `PRD_EOP`, `BM_CTL_*`); `struct cs5535audio_dma_ops`, `struct cs5535audio_dma`, and `struct cs5535audio`. Integration role: this is the ABI between the probe/mixer, PCM, PM, and OLPC files; the inline OLPC stubs let the rest of the driver compile unchanged when `CONFIG_OLPC=n`. Risks/study notes: all hardware access is raw port I/O with no accessor abstraction beyond macros; the descriptor layout and register constants are hardware ABI and must match the engine exactly.
