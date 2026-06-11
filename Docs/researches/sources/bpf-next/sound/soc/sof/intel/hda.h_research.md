# Research: sources/bpf-next/sound/soc/sof/intel/hda.h

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/hda.h`
- Purpose/Integration: Central ABI/header for Intel SOF HDA support: register definitions, DMA/IPC constants, stream/core/platform structures, feature flags, and cross-file function prototypes.
- Key symbols/deps/risks/study notes: key data types are `struct sof_intel_hda_dev`, `struct sof_intel_hda_stream`, `struct sof_intel_dsp_bdl`, and `struct hda_dai_widget_dma_ops`; macros define HDA BAR indices, stream register offsets, ROM/IPC states, quirk enums, and many platform register layouts. Study this file first when tracing control/data flow; risk is mostly maintenance-related because many platform files depend on these shared constants and inline helpers.
