# Research: sources/bpf-next/sound/drivers/vx/vx_cmd.h

Source group: `group-004214-4c7f90a8a739`
Grouped report: `Docs/researches/groups/group-004214-4c7f90a8a739_research.md`

## `sources/bpf-next/sound/drivers/vx/vx_cmd.h`
- Purpose: shared VX DSP command IDs, command metadata structure, protocol bit masks, notification IDs, and small inline helpers for encoding pipe/stream command words.
- Important symbols: `enum { CMD_VERSION ... CMD_GET_STREAM_VU_METER }`, `struct vx_cmd_info`, protocol masks like `COMMAND_RECORD_MASK`, `MASK_FIRST_FIELD`, `FIELD_SIZE`, and helpers `vx_set_pipe_cmd_params()` / `vx_set_stream_cmd_params()`.
- Dependencies/integration: included by all VX implementation files; its bitfield helpers encode the first DSP command word consumed by `vx_send_msg*()` in `vx_core.c`.
- Risks/study notes: comments show some omitted/disabled commands; the header is the protocol contract, so any mismatch with firmware expectations or with `vx_dsp_cmds[]` would be systemic.
