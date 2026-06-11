# Research: sources/bpf-next/net/xfrm/xfrm_user.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/net/xfrm/xfrm_user.c`
Purpose: Netlink user interface for XFRM/IPsec state and policy management. It validates user-supplied netlink attributes, constructs/destructs `xfrm_state`/`xfrm_policy`, handles dumps/queries, and multicasts kernel events.

Important symbols/configuration: `verify_newsa_info`, `xfrm_state_construct`, `xfrm_add_sa`, `xfrm_get_policy`, `xfrm_dispatch`, `xfrma_policy`, `netlink_mgr`; many paths are gated by `CONFIG_IPV6`, `CONFIG_XFRM_MIGRATE`, `CONFIG_XFRM_SUB_POLICY`, `CONFIG_SECURITY`. Attribute-policy tables and `xfrm_msg_min[]` define ABI expectations.

Dependencies/integration: Sits between `NETLINK_XFRM` requests and core XFRM state/policy code (`xfrm_state_*`, `xfrm_policy_*`, `xfrm_dev_*`, LSM hooks, translator/compat layer). Also registers an `xfrm_mgr` so kernel XFRM events are surfaced back to userspace.

Risks: Very large attack surface for malformed netlink input; correctness depends on tight length/protocol/mode checks and direction-specific invariants. Subtle compatibility risks exist around compat translation, replay/ESN handling, offload, security-context sizing, and mode-specific options like IPTFS.

Study notes: Read it as three layers: validation helpers, object construction/lookup/update handlers, then notification/dump plumbing. `xfrm_dispatch[]` is the routing table; `copy_to/from_user_*` helpers expose the stable userspace ABI.
