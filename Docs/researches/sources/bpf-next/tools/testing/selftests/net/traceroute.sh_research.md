# Research: sources/bpf-next/tools/testing/selftests/net/traceroute.sh

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/traceroute.sh`
- Purpose: shell selftest driver for IPv4/IPv6 `traceroute` and `traceroute6`, including VRF and RFC 5837 ICMP extension cases.
- Important symbols/config: `run_cmd`, version gates `check_traceroute*_version`, topology builders `create_ns`/`connect_ns`, per-scenario `setup_*`/`run_*`; requires `traceroute`, `traceroute6`, `jq`.
- Dependencies/integration: sources `lib.sh` for namespace lifecycle and result logging; uses `ip netns`, `sysctl`, bridges, VRFs, and sysctls like `net.ipv[46].icmp*_extension_mask`.
- Risks/study notes: output matching is grep-based and version-sensitive; version parsing is simplistic; tests rely on hardcoded addresses/topologies and on precise traceroute text formatting.
