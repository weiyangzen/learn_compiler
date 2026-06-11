# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_cmds.h

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_cmds.h`
- Purpose: declares session/core command helpers exported from `vpu_cmds.c`.
- Important symbols/config: public API is narrowly scoped around lifecycle (`configure/start/stop/abort/rst_buf`), buffer/timestamp operations, parameter updates, debug/snapshot/reset, and response/request cleanup.
- Dependencies/integration: consumed by codec frontends, core power-management paths, debugfs, and message handling.
- Risks/study notes: header mirrors transport-level API, not V4L2 semantics; callers must already hold/own valid `vpu_inst` or `vpu_core` state.
