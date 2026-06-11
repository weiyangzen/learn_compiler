# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6apm-lpass-dais.c

Source group: `group-004378-ba17b8ea4a73`
Grouped report: `Docs/researches/groups/group-004378-ba17b8ea4a73_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6apm-lpass-dais.c`
- Purpose: AudioReach/APM backend DAI driver for LPASS-facing ports such as HDMI/DP, MI2S, codec DMA, and similar non-FE endpoints.
- Important symbols/config: `struct q6apm_lpass_dai_data`, per-port `graph[]` and `module_config[]`, `q6dma_set_channel_map()`, `q6hdmi_hw_params()`, `q6apm_lpass_dai_prepare()`, and `q6apm_lpass_dai_trigger()`.
- Dependencies: port IDs from `q6dsp-lpass-ports.h` and DT bindings, graph APIs from `q6apm.h`, and AudioReach module configuration utilities.
- Integration role: binds static LPASS DAI descriptors to APM graph operations; machine drivers call standard DAI ops, and this layer translates them into graph-open/media-format/prepare/start/stop for each hardware endpoint.
- Risks: graph storage is indexed by `dai->id`, so correctness depends on `dai->id < APM_PORT_MAX`; `q6apm_lpass_dai_prepare()` assumes `graph[dai->id]` is already available for capture because `startup()` must have run first; `q6dma_set_channel_map()` mutates cached per-port config with no explicit reset on close.
- Study notes: playback graphs are opened lazily in `prepare`, capture graphs in `startup`; the comment explicitly calls out source-before-sink ordering requirements for DSP graph loading.
