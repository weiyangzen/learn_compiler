# Research: sources/bpf-next/drivers/infiniband/core/iwpm_msg.c

Source group: `group-001966-cf0772dac51c`
Grouped report: `Docs/researches/groups/group-001966-cf0772dac51c_research.md`

## `sources/bpf-next/drivers/infiniband/core/iwpm_msg.c`
- Purpose: user-kernel netlink protocol implementation for the iWARP port mapper daemon (`iwpmd`): registration, local mapping add/remove, remote mapping query, hello/version negotiation, and response handlers.
- Important symbols/configuration: globals `iwpm_ulib_version`, `iwpm_user_pid`, `echo_nlmsg_seq`; request senders `iwpm_register_pid()`, `iwpm_add_mapping()`, `iwpm_add_and_query_mapping()`, `iwpm_remove_mapping()`; callback handlers `iwpm_*_cb`; per-message nla policies.
- Dependencies: helper layer in `iwpm_util.*`, RDMA netlink multicast/unicast, port-map UAPI types from `<rdma/iw_portmap.h>`, `init_net`.
- Integration role: used by `iwcm.c` to translate CM socket tuples through userspace mapping logic, especially when NAT/port-mapping is involved.
- Risks: all state is global, not per-device or per-netns. Many failure cases intentionally degrade to “no mapper available” by returning 0, which avoids hard failure but can hide integration problems. Correct operation depends on seq-number matching and userspace ABI version checks.
- Study notes: registration is a handshake: register PID, then later mapping/query/remove messages use `iwpm_user_pid`. Remote peer info can arrive asynchronously via `iwpm_remote_info_cb()` and is stored for later passive-side lookup.
