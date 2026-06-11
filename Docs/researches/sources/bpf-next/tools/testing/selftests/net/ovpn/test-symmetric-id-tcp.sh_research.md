# Research: sources/bpf-next/tools/testing/selftests/net/ovpn/test-symmetric-id-tcp.sh

Source group: `group-004651-6e2e05316312`
Grouped report: `Docs/researches/groups/group-004651-6e2e05316312_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ovpn/test-symmetric-id-tcp.sh`
Purpose: wrapper that switches to TCP and symmetric IDs before sourcing `test.sh`. It exists to validate that the shared lifecycle, query, timeout, and notification logic still holds when tx/rx peer IDs are the same over TCP transport.
