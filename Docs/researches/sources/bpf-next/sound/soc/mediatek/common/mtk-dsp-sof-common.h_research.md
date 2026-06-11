# Research: sources/bpf-next/sound/soc/mediatek/common/mtk-dsp-sof-common.h

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/mediatek/common/mtk-dsp-sof-common.h`
Purpose: declarations for MediaTek SOF interop structures and helpers.

Important symbols/configuration: `struct sof_conn_stream`, `struct mtk_dai_link`, `struct mtk_sof_priv`, plus prototypes for SOF fixup/probe/OF parsing helpers.

Dependencies/integration: included by MediaTek machine/sound-card code that wants SOF-aware routing.

Risks/study notes: `struct sof_conn_stream` is the key mapping object between a normal link, a SOF BE link, a DAPM widget name, and stream direction.
