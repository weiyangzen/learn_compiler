# Research: sources/bpf-next/include/uapi/fwctl/cxl.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/fwctl/cxl.h`
- Purpose: CXL-specific FWCTL RPC payload definitions for mailbox commands.
- Important symbols/configuration: `struct fwctl_rpc_cxl` wraps CXL mailbox request header (`opcode`, `flags`, `op_size`) plus typed unions for feature commands; `struct fwctl_rpc_cxl_out` returns `size`, `retval`, and either typed supported-features output or raw payload via flexible array.
- Dependencies/integration: depends on `<cxl/features.h>` for typed mailbox payloads and plugs into generic `FWCTL_RPC` from `fwctl.h`.
- Risks: union overlays mean opcode must match the payload shape; output may be typed only for some commands and otherwise raw bytes; reserved fields are MBZ ABI surface.
- Study notes: the `__struct_group` usage makes the fixed header layout explicit and should be preserved by consumers doing size/version checks.
