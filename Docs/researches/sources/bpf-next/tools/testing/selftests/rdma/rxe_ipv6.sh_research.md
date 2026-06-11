# Research: sources/bpf-next/tools/testing/selftests/rdma/rxe_ipv6.sh

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/rdma/rxe_ipv6.sh`
Purpose: validates that creating and deleting an RXE link inside a network namespace correctly opens and closes the IPv6 UDP listener on port 4791.

Important symbols/configuration: uses fixed namespace/device names (`net6`, `veth0`, `veth1`, `rxe6`) and `IP6_ADDR=2001:db8::1/64`. `cleanup()` removes the namespace and unloads `rdma_rxe`.

Dependencies/integration: relies on `ip`, `rdma`, `ss`, `modinfo`, and `modprobe`; intended to be invoked by kselftest as a standalone script.

Risks: `exec > /dev/null` discards almost all output, so diagnosing failures depends entirely on explicit `echo` before exit and may still be limited. It does not check root explicitly, so privilege failures will surface indirectly.

Study notes: this is a narrow lifecycle test: namespace setup, RXE attach, port presence check, RXE delete, port absence check.
