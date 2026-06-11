# Research: sources/bpf-next/include/uapi/linux/tipc_netlink.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/tipc_netlink.h`
Defines the TIPC generic-netlink UAPI for management/inspection. `TIPC_GENL_V2_NAME`, `TIPC_GENL_V2_VERSION`, the `TIPC_NL_*` command enum, and the many nested `TIPC_NLA_*` attribute enums are the ABI surface; comments encode expected payload types (`u32`, `u64`, string, flag, nest, sockaddr_storage, tlv). It depends only on generic netlink conventions, so integration is with kernel/userspace message builders/parsers rather than direct structs. Main risk is enum-order ABI drift or mis-nesting/size mismatches across attributes; study it as a schema definition for TIPC admin tooling.
