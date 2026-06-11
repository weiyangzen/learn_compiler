# Research: sources/bpf-next/include/sound/sof/debug.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/sof/debug.h`
Purpose: SOF IPC ABI for DSP memory-usage debug reporting. It defines memory-zone enums and packed usage-report structs with flex-array elements; depends on the SOF base header. Integration role: host debug tooling consumes this layout, so `num_elems` and packed sizing must be treated as untrusted firmware data.
