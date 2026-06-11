# Research: sources/bpf-next/tools/testing/selftests/net/ipv6_flowlabel.sh

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ipv6_flowlabel.sh`
- Purpose: namespace-isolated wrapper for IPv6 flowlabel management and datapath tests under several sysctl configurations.
- Important symbols/configuration:
  - Runs `./ipv6_flowlabel_mgr`.
  - Runs `./ipv6_flowlabel` with auto-flowlabels off, on, ping-socket mode, `IPV6_FLOWINFO_SEND`, and combined ping-socket+flowinfo-send.
  - Uses `./in_netns.sh` for each scenario to avoid shared label-manager DB conflicts.
- Dependencies/integration:
  - Requires the two compiled binaries and `sysctl`.
- Risks/notes:
  - The script is primarily isolation/config glue; the interesting behavioral assertions live in the two C programs.
