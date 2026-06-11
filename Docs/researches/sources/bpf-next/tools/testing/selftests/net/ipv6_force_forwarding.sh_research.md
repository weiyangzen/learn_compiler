# Research: sources/bpf-next/tools/testing/selftests/net/ipv6_force_forwarding.sh

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ipv6_force_forwarding.sh`
- Purpose: functional shell test for IPv6 per-interface `force_forwarding` overriding global forwarding disablement.
- Important symbols/configuration:
  - Three namespaces form sender/router/receiver with two veth pairs.
  - Router namespace globally sets `net.ipv6.conf.all.forwarding=0`.
  - Test 1 expects ping failure with `force_forwarding=0` on both router interfaces.
  - Test 2 expects ping success with `force_forwarding=1` on both interfaces.
- Dependencies/integration:
  - Sources `lib.sh` for namespace helpers and kselftest skip code.
- Risks/notes:
  - Treats presence of `/proc/sys/net/ipv6/conf/veth21/force_forwarding` as feature detection.
  - Only tests end-to-end forwarding outcome; does not inspect forwarding state interactions beyond basic success/failure.
