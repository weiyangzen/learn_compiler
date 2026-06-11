# Research: sources/bpf-next/drivers/w1/w1_netlink.h

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/w1/w1_netlink.h`
- Purpose: protocol definition for w1 connector/netlink traffic between userspace and kernel.
- Important symbols: `enum w1_cn_msg_flags` currently defines `W1_CN_BUNDLE`; `enum w1_netlink_message_types` distinguishes notifications (`*_ADD`, `*_REMOVE`) from command-bearing messages (`W1_MASTER_CMD`, `W1_SLAVE_CMD`, `W1_LIST_MASTERS`).
- ABI structs: `struct w1_netlink_msg` carries message type, status, payload length, and either master ID or 8-byte slave ID; `struct w1_netlink_cmd` is the variable-length per-command record embedded in `w1_netlink_msg.data`.
- Dependencies/integration: includes `linux/connector.h` and `w1_internal.h`; kernel-only prototypes expose `w1_netlink_send`, `w1_init_netlink`, and `w1_fini_netlink`.
- Risks: this is ABI-facing layout code with flexible arrays and packed length semantics; any field change is protocol-sensitive. Comments note that a single connector payload may contain multiple `cn_msg` / `w1_netlink_msg` / `w1_netlink_cmd` objects when bundling is used.
- Study notes: command enum mixes bus I/O, topology enumeration, and synthetic slave add/remove operations; userspace parsers must treat `len` fields as authoritative.
