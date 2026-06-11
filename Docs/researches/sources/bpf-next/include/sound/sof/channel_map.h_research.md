# Research: sources/bpf-next/include/sound/sof/channel_map.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/sof/channel_map.h`
Purpose: ABI definitions for channel transformation maps passed through SOF IPC. Important structs are packed/flex-array `sof_ipc_channel_map` and `sof_ipc_stream_map`, with Q2.30 coefficient arrays and bitmask-driven channel selection; depends on SOF IPC header types from UAPI/internal headers. Integration role: binary layout matters for firmware/userspace interoperability, so any field reordering or padding change is ABI-sensitive.
