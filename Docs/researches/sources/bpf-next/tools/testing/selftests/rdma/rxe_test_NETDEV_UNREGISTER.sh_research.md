# Research: sources/bpf-next/tools/testing/selftests/rdma/rxe_test_NETDEV_UNREGISTER.sh

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/rdma/rxe_test_NETDEV_UNREGISTER.sh`
Purpose: verifies kernel cleanup when the backing netdev disappears without explicitly deleting the RXE link first. It targets the NETDEV_UNREGISTER teardown path.

Important symbols/configuration: fixed names `tun0`, `rxe0`, and port `4791`. The final checks require both `rdma link show` failure and port disappearance.

Dependencies/integration: depends on `modprobe`, `ip`, `rdma`, and `ss`; can be run by the kselftest harness as a shell script.

Risks: no explicit root check. The cleanup function uses unquoted shell variables in `rdma link del $RXE_NAME` / `ip link del $DEV_NAME`, which is harmless with current constants but less robust stylistically.

Study notes: compared with the other RDMA scripts, this one explicitly validates automatic kernel-side RXE object destruction.
