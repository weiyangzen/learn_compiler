# Research: sources/bpf-next/tools/perf/tests/shell/base_probe/test_adding_kernel.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/base_probe/test_adding_kernel.sh`
- Purpose: broad lifecycle test for kernel probes: add, list, use, duplicate, wildcard, error handling, return probes, and delete.
- Important symbols/config: `TEST_PROBE` defaults to `inode_permission`; exercises `perf probe` add/delete/list variants, `perf stat` on `probe:*`, dry-run, force-add naming (`_N` suffix), wildcard add/remove, non-existing variable handling, and `%return $retval` probing.
- Dependencies/integration: uses `probe_vfs_getname.sh`, shared regex helpers, tracefs/debugfs, and kernel debuginfo when available.
- Risks/study notes: one of the most environment-sensitive shell tests here; many assertions are on exact CLI text and kernel probeability.
