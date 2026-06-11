# Research: sources/bpf-next/sound/drivers/vx/vx_cmd.c

Source group: `group-004214-4c7f90a8a739`
Grouped report: `Docs/researches/groups/group-004214-4c7f90a8a739_research.md`

## `sources/bpf-next/sound/drivers/vx/vx_cmd.c`
- Purpose: central DSP command table for VX hardware plus a helper to initialize request/message headers (`vx_rmh`).
- Important symbols: `vx_dsp_cmds[]` indexed by `CMD_*`, each entry carrying opcode, command length, status-size mode, and fixed status length; `vx_init_rmh()`.
- Dependencies/integration: tightly coupled to `vx_cmd.h` enum order and to `struct vx_rmh`/`RMH_SSIZE_*` definitions from the VX core headers; used by core, mixer, PCM, and UER code before sending DSP messages.
- Risks/study notes: enum/table index alignment is critical; `vx_init_rmh()` sets only command/status metadata and `Cmd[0]`, so callers must explicitly fill remaining words and should not assume a zeroed structure unless they initialized it.
