# Research: sources/bpf-next/tools/testing/selftests/damon/sysfs_memcg_path_leak.sh

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/damon/sysfs_memcg_path_leak.sh`
Purpose: regression test for memory leaks when repeatedly writing a memcg filter path in DAMON sysfs. Important symbols: direct setup of one filter directory under `.../schemes/0/filters/0`, 128 repeated writes to `memcg_path`, then `echo scan > /sys/kernel/debug/kmemleak` and report inspection. Dependencies: root, DAMON admin sysfs, kmemleak enabled/debugfs exposed. Integration role: targeted kernel regression reproducer for a sysfs-path allocation leak. Risks: references `ksft_skip` without defining it locally; relies on kmemleak signal quality and system-wide debugfs state. Study notes: unlike many DAMON tests, this one is specifically about leak detection after repeated control-plane writes.
