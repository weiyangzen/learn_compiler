# Research: sources/bpf-next/tools/testing/selftests/net/fdb_flush.sh

Source group: `group-004640-5bf168eb5524`
Grouped report: `Docs/researches/groups/group-004640-5bf168eb5524_research.md`

## `sources/bpf-next/tools/testing/selftests/net/fdb_flush.sh`
- Purpose: exercises `bridge fdb flush` filtering for VXLAN and bridge devices across device, VNI, src VNI, port, dst IP, nexthop ID, entry state, flags, combined arguments, and remote-attribute matching.
- Important symbols: `MAC_POOL_1/2`, `fdb_add_mac_pool_*()`, `fdb_check_n_entries_by_dev_filter()`, the `vxlan_test_flush_by_*` family, `bridge_test_flush_by_*`, and `bridge_vxlan_test_flush()`; `setup()` creates two VXLAN devices and two bridges inside a namespace.
- Dependencies/integration: depends on root, `bridge`/`ip` tooling with VXLAN flush support, `lib.sh`, and kernel support for remote-attribute flush paths.
- Risks/study notes: verification is string/grep-based over `bridge fdb show`, so output-format changes would hurt; some tests rebuild `vx10` in `external` mode to expose `src_vni`; `bridge_vxlan_test_flush()` explicitly expects a mixed bridge/VXLAN operation to partially fail while still flushing bridge entries.
