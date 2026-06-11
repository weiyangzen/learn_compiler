# Research: sources/bpf-next/tools/testing/selftests/rdma/rxe_socket_with_netns.sh

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/rdma/rxe_socket_with_netns.sh`
Purpose: tests that multiple RXE instances layered over local TUN devices share port behavior correctly: deleting one instance should not drop the port while another is still active.

Important symbols/configuration: uses `tun0`, `tun1`, `rxe0`, `rxe1`, and the fixed UDP port `4791`. `MODS` lists `tun` and `rdma_rxe` for load/unload.

Dependencies/integration: requires root and tools `ip`, `rdma`, `ss`, `modprobe`. Standalone shell kselftest.

Risks: the script name mentions “with_netns” but the visible code never creates a network namespace; the scenario is local TUN-only. That mismatch may confuse maintainers or indicate renamed scope.

Study notes: the behavioral contract is reference counting around the shared RXE UDP listener.
