# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_imem.h

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_imem.h`
- Purpose: declares the IMEM object model, channel/pipe abstractions, phase enums, timers, and public APIs that the rest of the driver uses to manage shared memory transport.
- Important symbols: `struct ipc_pipe`, `struct ipc_mem_channel`, `enum ipc_phase`, `struct iosm_imem`, timer and timeout constants, `IPC_CB()` helper over `skb->cb`.
- Dependencies/integration: foundational header shared across PCIe, protocol, mux, port, flash, and devlink layers; it defines the object graph that almost every source file navigates.
- Risks/study notes: the state model is explicit here; understanding `IMEM_CHANNEL_*`, `IPC_P_*`, and the fixed `IPC_MEM_MAX_CHANNELS`/`IPC_MEM_MAX_PIPES` limits is required before reviewing any higher layer behavior.
