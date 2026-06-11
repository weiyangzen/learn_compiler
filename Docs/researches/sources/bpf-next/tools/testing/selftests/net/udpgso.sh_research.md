# Research: sources/bpf-next/tools/testing/selftests/net/udpgso.sh

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/udpgso.sh`
- Purpose: shell harness that prepares loopback or dummy-device MTU/offload configurations and invokes `udpgso` in isolated namespaces.
- Important symbols/config: `test_dev_mtu`, `test_route_mtu`, `test_hw_gso_hw_csum`, `test_sw_gso_hw_csum`, `test_sw_gso_sw_csum`; main body runs IPv4/IPv6 cmsg, setsockopt, connected, msg_more, and no-recv offload cases.
- Dependencies/integration: `ip`, `ethtool`, `in_netns.sh`, `./udpgso`.
- Risks/study notes: special internal invocation mode expects `test_* -- cmd`; brittle if called differently, but controlled by the script itself.
