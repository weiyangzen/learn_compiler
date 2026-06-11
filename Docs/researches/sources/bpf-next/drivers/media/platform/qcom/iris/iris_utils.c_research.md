# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_utils.c

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_utils.c`
Contains generic helpers for macroblock calculations, split-mode detection, buffer completion, session-response waiting, session lookup, and aggregate per-core capacity checks. Important functions are `iris_wait_for_session_response()` which temporarily drops `inst->lock` around completion waits, and `iris_check_core_mbpf()` / `iris_check_core_mbps()` which enforce global platform limits across active instances. Risks include timeout pushing the instance into `IRIS_INST_ERROR`, and aggregate checks depending on current per-instance format/rate fields being updated before admission decisions.
