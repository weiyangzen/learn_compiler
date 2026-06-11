# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6prm.h

Source group: `group-004379-9189ecc6a014`
Grouped report: `Docs/researches/groups/group-004379-9189ecc6a014_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6prm.h`
- Purpose: public PRM header defining firmware-visible clock/core IDs and exported control APIs.
- Important configuration: many `Q6PRM_LPASS_CLK_ID_*` numeric constants, clock-source defaults (`Q6PRM_LPASS_CLK_SRC_INTERNAL`, `Q6PRM_LPASS_CLK_ROOT_DEFAULT`), and hardware-core IDs (`LPASS`, `DCODEC`).
- Exports: prototypes for `q6prm_set_lpass_clock()`, `q6prm_vote_lpass_core_hw()`, `q6prm_unvote_lpass_core_hw()`.
- Integration role: shared between PRM backend and clock-registration code; numeric IDs are ABI with DSP firmware.
- Risks / notes: several comments/labels are typo-prone (`Quartnery`, `NPL MCLK for WSA2 core` vs 2X naming); the numeric values matter more than comment text.
