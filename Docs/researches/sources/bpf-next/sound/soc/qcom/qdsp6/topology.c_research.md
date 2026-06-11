# Research: sources/bpf-next/sound/soc/qcom/qdsp6/topology.c

Source group: `group-004379-9189ecc6a014`
Grouped report: `Docs/researches/groups/group-004379-9189ecc6a014_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/topology.c`
- Purpose: parses Qualcomm AudioReach topology firmware into runtime graph/subgraph/container/module objects and wires ASoC topology controls/widgets to DSP graph metadata.
- Key symbols: allocators for `audioreach_graph_info`, `audioreach_sub_graph`, `audioreach_container`, `audioreach_module`; token scanners `audioreach_get_*_array()` and `audioreach_parse_*_tokens()`; exported initializer `audioreach_tplg_init()`.
- Integration: `audioreach_tplg_ops` plugs into `snd_soc_tplg_component_load()`, handling control/widget/route/link callbacks; mixers use `struct snd_ar_control` to connect FE/BE subgraphs; PGA widgets bind `audioreach_pga_event()` to push gain post-power-up.
- Dependencies: firmware file path is `qcom/<card->driver_name>/<card->name>-tplg.bin`; relies heavily on `snd_ar_tokens.h`, `idr`, AudioReach/Q6 APM types, and DAPM widget/control private storage.
- Risks / study notes: several parsers assume vendor arrays exist and do not null-check before dereference; unsupported widget/module types often return `-EINVAL`; graph connectivity is stored by mutating shared `graph_info`, so duplicate/incorrect topology tokens can break routing globally.
