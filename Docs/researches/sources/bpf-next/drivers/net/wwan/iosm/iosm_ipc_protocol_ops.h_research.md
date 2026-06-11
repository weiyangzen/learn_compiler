# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_protocol_ops.h

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_protocol_ops.h`
- Purpose: declares the on-wire/on-shared-memory protocol types used by `iosm_ipc_protocol_ops.c`, including message formats, TD format, message prep API, and completion status enums.
- Important symbols/configuration: `SIZE_MASK`, `COMPLETION_STATUS`, `RESET_BIT`; message enums `ipc_mem_msg`, `ipc_mem_msg_cs`; TD completion enum `ipc_mem_td_cs`; dispatcher enum `ipc_msg_prep_type`; packed ABI structs like `struct ipc_mem_msg_open_pipe` and `struct ipc_protocol_td`.
- Dependencies/integration: this header is the ABI contract between AP driver code and modem firmware/shared memory, so field order, width, and `__packed` layout matter. External code consumes the exported helpers for prep/process/send/cleanup.
- Risks/study notes: the comments document semantic meaning of completion/status bits and sleep/reset behavior; any layout change would be firmware-visible. Study this first when reasoning about shared-memory compatibility.
