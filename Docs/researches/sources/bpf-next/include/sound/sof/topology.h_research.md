# Research: sources/bpf-next/include/sound/sof/topology.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/sof/topology.h`
Purpose: SOF topology/component/pipeline creation ABI. It defines component types, memory capability flags, generic component/config structs, host/DAI/mixer/volume/SRC/ASRC/tone/process payloads, free/reply messages, pipeline creation/connect/ready structs, and event enums; depends on the SOF base header. Integration role: topology loaders serialize these structures to firmware, so this file is the schema for pipeline construction and strongly ABI-bound.
