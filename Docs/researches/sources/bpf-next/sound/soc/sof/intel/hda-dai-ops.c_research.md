# Research: sources/bpf-next/sound/soc/sof/intel/hda-dai-ops.c

Source group: `group-004388-eca1bcffaa44`
Grouped report: `Docs/researches/groups/group-004388-eca1bcffaa44_research.md`

## `sources/bpf-next/sound/soc/sof/intel/hda-dai-ops.c`
- Purpose: selects and implements per-widget DMA/link operation tables used by HDA/SSP/DMIC/SoundWire back-end DAIs, with separate IPC3, IPC4, chain-DMA, and dspless variants.
- Important symbols: many `struct hda_dai_widget_dma_ops` instances (`hda_ipc4_dma_ops`, `ssp_ipc4_dma_ops`, `hda_ipc3_dma_ops`, dspless variants); stream assignment helpers like `hda_link_stream_assign()`; trigger helpers `hda_trigger()`, `hda_ipc4_pre_trigger()`, `hda_ipc4_post_trigger()`; selector `hda_select_dai_widget_ops()`.
- Dependencies: requires HDA link support, SOF IPC4 pipeline/copy infrastructure, HD-audio ext stream APIs, and widget/private data types from the wider SOF topology layer.
- Integration role: this is the policy layer that decides how a DAI widget maps to host/link DMA resources and whether trigger sequencing must include IPC4 pipeline state transitions.
- Risks/study notes: behavior differs materially by `ipc_type`, `dspless_mode_selected`, DAI type, and hardware generation; chain-DMA availability is intentionally restricted; pipeline `started_count` and `skip_during_fe_trigger` mutate IPC4 state, so trigger ordering matters.
