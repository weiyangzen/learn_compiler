# Research: sources/bpf-next/tools/testing/selftests/net/ipvtap_test.sh

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ipvtap_test.sh`
- Purpose: concurrency-oriented shell test for `ipvtap` address management, trying to surface duplicate IP assignment conflicts across many namespaces.
- Important symbols/configuration:
  - Environment: one host namespace, one peer namespace, and `NS_COUNT=32` test namespaces each with an `ipvtap` device linked to the host-side veth.
  - `test_ip_set_thread()` repeatedly adds/removes random IPv4 and IPv6 addresses on `ipvlan0`.
  - `test_ip_set()` runs one background mutation thread per namespace under `timeout`, then scans all resulting addresses for duplicates.
- Dependencies/integration:
  - Sources `lib.sh`; uses `tests_run`, `require_command`, `log_test`, and namespace helpers.
- Risks/notes:
  - The stress pattern intentionally creates race opportunities by mixing random add/remove operations rather than replaying deterministic sequences.
  - Namespace variable indirection (`${!ns}`) makes the script slightly hard to follow.
  - Validation only checks final steady-state uniqueness, not transient misbehavior.
