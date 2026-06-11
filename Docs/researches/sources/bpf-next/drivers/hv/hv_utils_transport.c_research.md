# Research: sources/bpf-next/drivers/hv/hv_utils_transport.c

Source group: `group-001875-a2685a2a76a1`
Grouped report: `Docs/researches/groups/group-001875-a2685a2a76a1_research.md`

## `sources/bpf-next/drivers/hv/hv_utils_transport.c`
- Purpose: kernel/userspace transport abstraction used by Hyper-V util services, supporting both misc char-device and connector/netlink delivery modes with reset/destroy semantics.
- Key symbols/config: global `hvt_list`; transport lifecycle `hvutil_transport_init()`, `hvutil_transport_send()`, `hvutil_transport_destroy()`; file ops `hvt_op_read/write/poll/open/release`; mode machine `HVUTIL_TRANSPORT_INIT/NETLINK/CHARDEV/DESTROY`.
- Dependencies/integration/risk/study notes: shared by KVP and VSS; only one outbound message buffer (`outmsg`) can be outstanding in char-device mode, and destroy/open/release interactions are synchronized with mutexes and a completion, making mode transitions and reset handling the key areas to study.
