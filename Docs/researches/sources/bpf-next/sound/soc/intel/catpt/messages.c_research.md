# Research: sources/bpf-next/sound/soc/intel/catpt/messages.c

Source group: `group-004362-6518db59c98f`
Grouped report: `Docs/researches/groups/group-004362-6518db59c98f_research.md`

## `sources/bpf-next/sound/soc/intel/catpt/messages.c`
Thin marshalling layer for firmware IPC ABI: wraps global and stream commands such as version query, stream allocation/free, device-format programming, Dx entry, mixer info, reset/pause/resume, volume, write position, and loopback mute. The most interesting piece is `catpt_ipc_alloc_stream()`, which manually reshapes a struct around a flex-array payload using `offsetof()`/`memmove()`; risks are ABI fragility from packed structs/bitfields and the fact that payload sizing is fully caller-driven.
