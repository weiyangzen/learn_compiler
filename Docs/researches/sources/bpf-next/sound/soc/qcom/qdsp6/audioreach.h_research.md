# Research: sources/bpf-next/sound/soc/qcom/qdsp6/audioreach.h

Source group: `group-004377-3d05bce05a82`
Grouped report: `Docs/researches/groups/group-004377-3d05bce05a82_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/audioreach.h`
- Purpose: protocol/ABI header for AudioReach/APM/Q6 packet formats, module IDs, parameter IDs, graph/container/module data models, and exported helper prototypes.
- Important symbols/configuration:
  - Module IDs: PCM, I2S, gain, codec DMA, display port, SAL, speaker protection, decoders, shared-memory endpoints.
  - APM commands/params: graph open/start/stop/close, shared memory map/unmap, per-module config IDs.
  - Packed ABI structs: command headers, module param headers, media-format payloads, graph/subgraph/container/module connection records.
  - In-memory graph model: `audioreach_graph_info`, `audioreach_sub_graph`, `audioreach_container`, `audioreach_module`, `audioreach_module_config`.
- Dependencies: Linux APR types, ALSA/SOC types, UAPI `snd_ar_tokens.h`.
- Integration role: shared contract between AudioReach packet builders and the rest of the QDSP6 audio stack; binary compatibility depends on exact values and packed layouts here.
- Risks/study notes:
  - Duplicate macro definitions exist (`MODULE_ID_WR_SHARED_MEM_EP`, `APM_CONTAINER_CAP_ID_PP`).
  - Typo `PORT_ID_I2S_OUPUT` is part of the visible API surface.
  - Flexible-array packed structs and magic IDs make this header ABI-critical; even cosmetic refactors need care.
