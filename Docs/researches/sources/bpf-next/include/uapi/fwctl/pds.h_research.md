# Research: sources/bpf-next/include/uapi/fwctl/pds.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/fwctl/pds.h`
- Purpose: AMD Pensando/PDS FWCTL device-info and RPC schema.
- Important symbols/configuration: `struct fwctl_info_pds` with `uctx_caps`; capability enum `PDS_FWCTL_QUERY_CAP` / `PDS_FWCTL_SEND_CAP`; `struct fwctl_rpc_pds` defines nested `in`/`out` payloads with opcode, endpoint, lengths, payload pointers, and firmware return value.
- Dependencies/integration: extends generic FWCTL info/RPC model for `FWCTL_DEVICE_TYPE_PDS`.
- Risks: dual length/pointer pairs on both directions require careful buffer ownership; reserved fields should stay zero for ABI growth.
- Study notes: unlike CXL’s typed union model, PDS RPC is mostly opaque endpoint/opcode plus linear payload buffers.
