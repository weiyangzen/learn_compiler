# Research: sources/bpf-next/net/mptcp/pm_userspace.c

Source group: `group-004101-358f2e1cff00`
Grouped report: `Docs/researches/groups/group-004101-358f2e1cff00_research.md`

## `sources/bpf-next/net/mptcp/pm_userspace.c`

- Purpose: per-connection userspace path-manager state and netlink command implementation. It owns the MPTCP-socket-local address list used when userspace drives ADD_ADDR, subflow creation/destruction, priority changes, and address removal.
- Important symbols/configuration: `mptcp_for_each_userspace_pm_addr`, `mptcp_userspace_pm_append_new_local_addr()`, `mptcp_userspace_pm_delete_local_addr()`, `mptcp_userspace_pm_get_sock()`, and netlink handlers `mptcp_pm_nl_announce_doit()`, `mptcp_pm_nl_remove_doit()`, `mptcp_pm_nl_subflow_create_doit()`, `mptcp_pm_nl_subflow_destroy_doit()`.
- Dependencies: `protocol.h` PM helpers, token lookup via `mptcp_token_get_sock()`, PM core helpers such as `mptcp_pm_alloc_anno_list()`, `mptcp_pm_announce_addr()`, `mptcp_pm_remove_addr()`, `mptcp_pm_mp_prio_send_ack()`, and transport actions like `__mptcp_subflow_connect()` / `mptcp_close_ssk()`.
- Integration role: this is the userspace-controlled PM backend selected when `msk->pm.pm_type == MPTCP_PM_TYPE_USERSPACE`. `pm_netlink.c` dispatches here whenever a token-scoped PM command arrives.
- Risks: address entries are deduplicated by address and/or ID under subtle rules; `mptcp_userspace_pm_delete_local_addr()` has an explicit TODO about missing refcounting for reused entries; remove-by-ID manually adjusts `sk_omem_alloc` after `kfree_rcu_mightsleep()`, so memory accounting is delicate.
- Study notes: watch how `pm.lock` and the main socket lock are combined. The code generally validates token, PM mode, address family, flags, and ports before touching subflow state.
