# Research: sources/bpf-next/include/sound/sof/control.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/sof/control.h`
Purpose: SOF IPC control/event ABI for mixer, enum, switch, and binary controls. Key content: channel-position enum `sof_ipc_chmap`, control type/cmd enums, `sof_ipc_ctrl_data` with unioned flex arrays, and `sof_ipc_comp_event` for DSP-originated notifications; depends on generic SOF headers. Risks/study notes: packed unions plus `num_elems`/`elems_remaining`/`msg_index` mean parsers must validate sizes carefully to avoid malformed control payload handling.
