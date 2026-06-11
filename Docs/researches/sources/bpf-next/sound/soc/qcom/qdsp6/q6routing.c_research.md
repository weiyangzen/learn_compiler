# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6routing.c

Source group: `group-004379-9189ecc6a014`
Grouped report: `Docs/researches/groups/group-004379-9189ecc6a014_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6routing.c`
- Purpose: ASoC routing component that exposes mixer controls and DAPM routes between Qualcomm frontend multimedia sessions and many backend AFE/ADM ports.
- Key symbols: `struct session_data` tracks per-session/port routing state and open COPPs; global singleton `routing_data`; exported stream APIs `q6routing_stream_open()` and `q6routing_stream_close()`.
- Integration: large `Q6ROUTING_*` macros generate hundreds of `SOC_SINGLE_EXT` controls and DAPM routes; `routing_hw_params()` caches BE format/rate/channel info used later when `q6routing_stream_open()` calls `q6adm_open()` and `q6adm_matrix_map()`.
- Dependencies: Q6 ADM/AFE/ASM headers, ALSA SoC DAPM/control infrastructure, backend port IDs from dt-bindings.
- Risks / study notes: singleton global state means one device instance model; `stream_type` parameters are currently unused; mixer put/get paths change `session->port_id` without explicit locking; unsupported PCM formats leave `bits_per_sample` unchanged.
