# Research: sources/bpf-next/tools/testing/selftests/net/ovpn/test-large-mtu.sh

Source group: `group-004651-6e2e05316312`
Grouped report: `Docs/researches/groups/group-004651-6e2e05316312_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ovpn/test-large-mtu.sh`
Purpose: wrapper that sets `MTU=1500` before sourcing `test.sh`. Integration role is to rerun the common traffic/lifecycle suite with a larger overlay MTU to stress payload sizing and fragmentation-sensitive paths.
