# Research: sources/bpf-next/include/uapi/linux/connector.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/connector.h`
Purpose: generic connector transport header for kernel-to-userspace message routing over netlink. Important symbols: connector indices/values (`CN_IDX_PROC`, `CN_IDX_CIFS`, etc.), `CONNECTOR_MAX_MSG_SIZE`, `struct cb_id`, and `struct cn_msg`. Dependencies/integration: `cn_proc.h` and other connector clients build their payloads on top of `struct cn_msg`; routing is via the `(idx,val)` pair. Risks/study notes: index/value allocations are global ABI; `data[]` is flexible-array payload with length in `len`, so consumers must validate bounds and message family before casting.
