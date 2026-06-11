# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_state.c

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_state.c`
Implements instance state and sub-state transition validation for streaming lifecycle, DRC, drain, and pause handling. Key functions are `iris_inst_change_state()`, `iris_inst_change_sub_state()`, `iris_inst_state_change_streamon/streamoff()`, and `iris_allow_cmd()` for gating V4L2 START/STOP commands. Integration is broad across decode/encode stream control; visible risk is the debug log in `iris_inst_change_state()` prints the updated state as both “from” and “to” because `inst->state` is overwritten before logging.
