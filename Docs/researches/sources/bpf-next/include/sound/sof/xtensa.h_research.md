# Research: sources/bpf-next/include/sound/sof/xtensa.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/sof/xtensa.h`
Purpose: Xtensa-specific DSP oops dump layout for SOF. It wraps generic arch/platform oops headers and then lists Xtensa exception/state registers plus trailing AR register data; depends on the SOF base header. Integration role: crash dump decoders need this exact layout to interpret firmware panic/oops payloads.
