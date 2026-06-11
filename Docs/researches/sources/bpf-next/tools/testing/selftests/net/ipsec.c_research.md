# Research: sources/bpf-next/tools/testing/selftests/net/ipsec.c

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ipsec.c`
- Purpose: extensive XFRM/IPsec selftest that creates isolated namespaces and veth links, then exercises tunnel setup, state/policy netlink operations, event monitoring, ping-through-tunnel behavior, and some compat-structure-sensitive netlink paths.
- Important symbols/configuration:
  - Namespace setup: `init_namespaces()`, `veth_add()`, `init_child()`, `tunnel_set_route()`.
  - Netlink helpers: `rtattr_pack()`, `rtattr_begin()/end()`, `netlink_check_answer()`, `netlink_sock[_bind]()`.
  - XFRM operations: `xfrm_state_add/check/del`, `xfrm_policy_add/del`, `xfrm_prepare`, `xfrm_set`, `xfrm_cleanup`, `xfrm_state_allocspi`, `xfrm_monitor_acquire`, `xfrm_expire_state/policy`, `xfrm_spdinfo_attrs`.
  - Multi-process orchestration: test plan flows through pipes to child/grandchild pairs; results flow back through `results_fd`.
  - Algorithm matrix is encoded in `ah_list`, `comp_list`, `e_list`, `ae_list`; `proto_plan` and `compat_plan` drive kselftest planning.
- Dependencies/integration:
  - Uses `kselftest.h`, raw netlink/XFRM UAPI, socketpair-based control channels, and private network namespaces.
  - Parent writes descriptors; children execute the actual network/XFRM operations and report pass/fail.
- Risks/notes:
  - Large manual netlink message construction means ABI/layout sensitivity is central; comments explicitly discuss 32-bit vs 64-bit UABI differences.
  - `netlink_sock()` increments `seq_nr` incorrectly via `seq_nr++` when socket already exists; harmless here because callers usually keep one socket/seq pair, but it is easy to misread.
  - Some algorithm lists include entries unsupported on some kernels; failures therefore reflect actual backend availability or kernel regressions.
  - Study the process model first: parent namespace owns orchestration, child A initiates and validates tunnel traffic, child B mirrors control actions and replies.
