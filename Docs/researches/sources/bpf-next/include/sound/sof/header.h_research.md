# Research: sources/bpf-next/include/sound/sof/header.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/sof/header.h`
Purpose: core SOF IPCv3 header and message-ID definitions. It defines global/command type encoding macros, command IDs for topology/PM/component/DAI/stream/probe/trace/debug/test, max mailbox size, and the base packed headers/replies/oops headers; depends on Linux types and SOF ABI UAPI. Integration role: every other SOF IPCv3 header builds on this, so it is the root command namespace and binary framing contract.
