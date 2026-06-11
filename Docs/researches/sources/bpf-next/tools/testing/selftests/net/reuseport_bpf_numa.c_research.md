# Research: sources/bpf-next/tools/testing/selftests/net/reuseport_bpf_numa.c

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/reuseport_bpf_numa.c`
- Purpose and role: NUMA analogue of the CPU reuseport test, using eBPF and `bpf_get_numa_node_id()` to steer packets to one socket per NUMA node.
- Important symbols and dependencies: `attach_bpf()` loads a tiny eBPF program calling `BPF_FUNC_get_numa_node_id`, `send_from_node()` pins execution via `numa_run_on_node()`, and `receive_on_node()` validates socket index == node id. Uses libnuma and skips when NUMA is unavailable.
- Risks and study notes: more environment-sensitive than the CPU test because node numbering can be sparse and it checks `numa_nodes_ptr` membership. Good reference for BPF reuseport selection based on NUMA locality.
