# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_dpia.h

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_dpia.h`
- Purpose: public API for DPIA link training and related helpers.
- Key symbols/config: `DPIA_CLK_SYNC_DELAY` = 16000 us; exposes `dpia_perform_link_training()`, `dpia_training_abort()`, `dpia_get_eq_aux_rd_interval()`, `dpia_set_tps_notification()`.
- Dependencies: shared types via `link_dp_training.h`.
- Integration/risk/study notes: the header makes clear DPIA training is a separate training backend rather than just a flag inside standard DP training.
