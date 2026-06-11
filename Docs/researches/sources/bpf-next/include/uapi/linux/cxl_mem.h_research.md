# Research: sources/bpf-next/include/uapi/linux/cxl_mem.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/cxl_mem.h`
Purpose: ioctl ABI for issuing management commands to CXL memory devices and querying which commands are currently exposed. Important symbols: ioctls `CXL_MEM_QUERY_COMMANDS` and `CXL_MEM_SEND_COMMAND`, command ID generation via `CXL_CMDS`, lookup helpers `cxl_command_names[]` / `cxl_deprecated_commands[]`, and structs `cxl_command_info`, `cxl_mem_query_commands`, `cxl_send_command`. Dependencies/integration: uses userspace pointers, ioctl macros, and bit helpers like `GENMASK`/`BIT`; it bridges kernel policy with device mailbox-style commands, including a special RAW path. Risks/study notes: availability is runtime-queryable rather than fixed, deprecated IDs remain numerically present, and payload buffers are opaque little-endian blobs whose required sizes vary by command and exclusivity state.
