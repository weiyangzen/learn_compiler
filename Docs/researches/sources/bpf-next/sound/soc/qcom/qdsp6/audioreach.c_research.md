# Research: sources/bpf-next/sound/soc/qcom/qdsp6/audioreach.c

Source group: `group-004377-3d05bce05a82`
Grouped report: `Docs/researches/groups/group-004377-3d05bce05a82_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/audioreach.c`
- Purpose: packet-construction and command-submission implementation for Qualcomm AudioReach/APM graphs and module configuration.
- Important symbols:
  - Packet allocators: `audioreach_alloc_pkt()`, `_alloc_cmd_pkt()`, `_alloc_apm_cmd_pkt()`, `_alloc_graph_pkt()`.
  - Sync command helpers: `audioreach_send_cmd_sync()`, `audioreach_graph_send_cmd_sync()`.
  - Media/config dispatch: `audioreach_set_media_format()`, `audioreach_send_u32_param()`, `audioreach_compr_set_param()`, `audioreach_shared_memory_send_eos()`.
  - Many packed local structs/macros compute exact payload sizes and alignment for DSP ABI.
- Graph building: `audioreach_alloc_graph_pkt()` sizes and lays out subgraph/container/module-list/module-prop/module-connection sections, then `audioreach_populate_graph()` walks linked lists to fill them.
- Module configuration: dedicated builders exist for display-port sink, codec DMA, I2S, PCM, shared memory, MFC, SAL, gain, speaker protection, and logging modules; `audioreach_set_media_format()` dispatches by `module_id`.
- Dependencies: APR/GPR transport, `q6apm` graph/service APIs, ALSA codec enums and DAI format flags, protocol constants from `audioreach.h`.
- Integration role: this is the userspace-independent DSP control plane for graph open/configure/start flows used by QDSP6 audio drivers.
- Risks:
  - `audioreach_set_default_channel_mapping()` only handles 1, 2, or 4 channels.
  - Many payload builders assume exact packed sizes/alignment; any struct drift breaks DSP ABI.
  - `speaker_protection_vi` allocates with `audioreach_alloc_apm_cmd_pkt()` and manually frees after send; most other builders use `__free(kfree)`, so this function is easier to regress during edits.
- Study notes: understand the payload-size macros first; almost every function is “compute packed size, allocate GPR/APM packet, fill param headers, send sync”.
