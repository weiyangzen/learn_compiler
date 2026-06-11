# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/custom_multipath_hash.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/custom_multipath_hash.sh`
Custom FIB multipath hash test on a plain routed ECMP topology, varying source/destination IPs, ports, and IPv6 flow labels, then checking per-path packet counts (`rp11` vs `rp12`) against a coarse ±20% balance threshold. It depends on VRF helpers, `sysctl_set/restore`, `bc`, and Mausezahn; study the field masks (`fib_multipath_hash_fields`) and note the test’s heuristic nature rather than exact bucket accounting.
