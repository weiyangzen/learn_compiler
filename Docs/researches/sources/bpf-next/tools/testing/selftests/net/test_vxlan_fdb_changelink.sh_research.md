# Research: sources/bpf-next/tools/testing/selftests/net/test_vxlan_fdb_changelink.sh

Source group: `group-004655-6b62a63de3f6`
Grouped report: `Docs/researches/groups/group-004655-6b62a63de3f6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/test_vxlan_fdb_changelink.sh`
- Purpose: regression script for VXLAN default-remote/FDB behavior across `ip link set`, including multicast group membership updates when remote changes.
- Important tests: `test_set_remote()` appends two all-zero FDB default remotes, changes `remote` with `ip link set`, and asserts both remotes still exist; `test_change_mc_remote()` creates a VXLAN device with multicast remote and checks IGMP membership transitions for MC->MC and MC->UC remote changes.
- Helpers: `check_remotes()` counts zero-MAC FDB entries; `fmt_remote()` chooses `group` vs `remote` syntax; `check_membership()` parses `netstat -n --groups` output for expected memberships.
- Dependencies: sources `lib.sh`, uses helper wrappers like `adf_ip_link_add`, `adf_ip_link_set_up`, `tests_run`, and `defer_scopes_cleanup`; requires `bridge`, `ip`, and `netstat` for multicast membership test.
- Integration role: verifies changelink semantics for VXLAN control-plane state, not data-plane packet forwarding.
- Risks/study notes: multicast membership parsing is string-based and interface-name specific; the FDB remote test only checks entry count, not full entry contents.
