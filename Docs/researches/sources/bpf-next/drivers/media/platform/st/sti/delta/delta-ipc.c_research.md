# Research: sources/bpf-next/drivers/media/platform/st/sti/delta/delta-ipc.c

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-ipc.c`
- Purpose: synchronous host-to-firmware IPC transport over RPMsg for decoder instance open/configure/decode/close.
- Important symbols: `enum delta_ipc_fw_command`, packed message structs, `delta_ipc_open/set_stream/decode/close`, RPMsg callback `delta_ipc_cb()`, `IPC_SANITY_TAG`.
- Dependencies: RPMsg framework, DELTA core types, and DMA buffer helpers from `delta-mem.h`.
- Integration role: codec backends use this as their firmware RPC layer. It allocates shared DMA memory, passes physical addresses to firmware, waits on `completion`, and records firmware-side instance handles.
- Risks: synchronous waiting with fixed `IPC_TIMEOUT` can stall paths; callback trusts `host_hdl` returned from firmware after only a tag check; pointer-range validation uses arithmetic on `void *`; shared `completion`/`cb_err` state is reused per context.
- Study notes: the design avoids command-payload copies after `open()` by forcing later params/status buffers to live inside a preallocated shared IPC buffer.
