# Research: sources/bpf-next/drivers/soc/qcom/trace_icc-bwmon.h

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/qcom/trace_icc-bwmon.h`
Purpose: Single tracepoint for Qualcomm ICC bandwidth monitor updates.

Important symbols/configuration: `qcom_bwmon_update` records monitor `name` plus measured, upward, and downward bandwidth in kbps. `TRACE_SYSTEM` is `icc_bwmon`.

Dependencies/integration: Generic tracepoint header. `TRACE_INCLUDE_PATH` is explicitly relative to `../../drivers/soc/qcom/`, unlike the other local headers.

Risks/study notes: Path override is important for trace codegen; moving the header without adjusting it would break trace generation.
