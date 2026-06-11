# Research: sources/bpf-next/tools/testing/selftests/net/ip_local_port_range.sh

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ip_local_port_range.sh`
- Purpose: runs `ip_local_port_range` inside a fresh namespace with required sysctl state.
- Important symbols/configuration:
  - Uses `./in_netns.sh`.
  - Enables `net.mptcp.enabled=1`.
  - Sets `net.ipv4.ip_local_port_range="40000 49999"`.
- Dependencies/integration:
  - Thin wrapper around the compiled `./ip_local_port_range` test binary.
- Risks/notes:
  - The C test’s assumptions are invalid without this wrapper; direct execution would be misleading.
