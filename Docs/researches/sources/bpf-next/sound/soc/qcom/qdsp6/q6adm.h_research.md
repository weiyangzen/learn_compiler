# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6adm.h

Source group: `group-004377-3d05bce05a82`
Grouped report: `Docs/researches/groups/group-004377-3d05bce05a82_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6adm.h`
- Purpose: small public interface for the ADM service wrapper.
- Important symbols: `ADM_PATH_PLAYBACK`, `ADM_PATH_LIVE_REC`, `MAX_COPPS_PER_PORT`, `NULL_COPP_TOPOLOGY`, `struct route_payload`, opaque `struct q6copp`, and the `q6adm_open/close/get_copp_id/matrix_map` prototypes.
- Dependencies: none beyond standard C types expected by consumers.
- Integration role: exposes just enough ADM API for other QDSP6 audio components to open COPPs and program stream routing.
- Risks/study notes: `route_payload` uses fixed-size arrays keyed by `MAX_COPPS_PER_PORT`; callers must keep `num_copps` within bounds because no type-level protection exists here.
