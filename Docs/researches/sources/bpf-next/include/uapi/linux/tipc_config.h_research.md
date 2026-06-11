# Research: sources/bpf-next/include/uapi/linux/tipc_config.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tipc_config.h`
Purpose: TIPC configuration-management message ABI over generic netlink or TIPC sockets. Important symbols: public/protected/private command ids, TLV type ids, link parameter limits, config structs (`tipc_node_info`, `tipc_link_info`, `tipc_bearer_config`, `tipc_link_config`, `tipc_name_table_query`), TLV helper macros/functions, and config message headers (`tipc_genlmsghdr`, `tipc_cfg_msg_hdr`); depends on `<linux/types.h>`, `<linux/string.h>`, `<linux/tipc.h>`, and `<asm/byteorder.h>`. Integration role: userspace tools build TLV-encoded requests and parse replies for topology, bearer/link config, stats, and name-table introspection. Risks/study: byte order and 4-byte TLV alignment are explicit wire-format rules, error reporting is encoded as special TLVs, and many command ids are preserved as obsolete placeholders.
