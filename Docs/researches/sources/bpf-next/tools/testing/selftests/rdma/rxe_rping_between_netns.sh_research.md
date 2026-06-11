# Research: sources/bpf-next/tools/testing/selftests/rdma/rxe_rping_between_netns.sh

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/rdma/rxe_rping_between_netns.sh`
Purpose: creates host/namespace RXE devices and verifies end-to-end RDMA traffic with `rping`. It tests both listener creation and actual data-path connectivity.

Important symbols/configuration: fixed namespace `test1`, veth pair names, IPv4 addresses `1.1.1.1/24` and `1.1.1.2/24`, and port `4791`. `check_port()` abstracts host-vs-namespace socket validation.

Dependencies/integration: requires root, `rdma_rxe`, `ip`, `rdma`, `ss`, `ping`, and `rping`. The cleanup path removes both RXE links, veth, namespace, and module.

Risks: background `rping -s` startup is synchronized only by `sleep 1`, which is timing-sensitive. Like the other RDMA scripts, it suppresses stdout globally and depends on explicit failure echos.

Study notes: this is the only visible RDMA test that exercises user-space RDMA traffic, not just kernel socket lifecycle.
